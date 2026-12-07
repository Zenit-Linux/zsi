# zsi — uruchamianie Z#

**Wersja 0.2.0** (numeracja: `Z-Sharp/docs/VERSIONING.md`). Obsługuje cechy i kompilację warunkową `#[when(...)]` (edycja 0.2) przez zmienne `ZS_FEATURES`, `ZS_FLAGS`, `ZS_PROFILE`, `ZS_EDITION` — zob. `Z-Sharp/docs/FEATURES.md`.

`zsi` ma trzy tryby wykonania; domyślny nie potrzebuje żadnego kompilatora.

| Polecenie | Tryb | Wymaga |
|---|---|---|
| `zsi prog.zsharp [arg...]` | **interpreter drzewa (tree-walk)** — własny interpreter IR napisany w Z# (`Z-Sharp/lib/interp.zsharp`) | tylko `zsi` |
| `zsi --jit prog.zsharp [arg...]` | **JIT LLVM w procesie** (ORC LLJIT przez LLVM-C API, `zsc jit`) — kod maszynowy powstaje w pamięci, bez pliku wykonywalnego | `zsc` + `libzsllvm` (LLVM ≥ 21) |
| `zsi --native prog.zsharp [arg...]` | kompilacja AOT przez `zsc` z trwałym cache, potem uruchomienie binarki | `zsc` (LLVM ≥ 21) |

Działa także jako `#!/usr/bin/env zsi`.

```
zsi prog.zsharp a b          # System.args()[0] = prog.zsharp
zsi -e 'echo 6 * 7;'         # fragment (z --jit: przez JIT)
zsi --check prog.zsharp      # składnia + sema + linkowanie + zgodność z IR (bez uruchamiania, bez zsc)
zsi --compile prog.zsharp -o prog      # samodzielna binarka (zsc build)
zsi --emit-zbc prog.zsharp -o prog.zbc
zsi --native --no-cache | --clean-cache | --cache-dir | --legacy | --zsc <ścieżka>
```

## Interpreter drzewa
Etapy: parser → sema → link (moduły, desugaringi: klasy, domknięcia, traits, interpolacja) → IR (`ir.lower_ex`) → wykonanie IR drzewem.
Ten sam podzbiór języka i ta sama semantyka co backendy natywne: operatory i funkcje wbudowane wykonuje ten sam runtime, w którym zbudowano
interpreter (wyjątki, tablice COW, komunikaty błędów są zgodne — testy conformance przechodzą 11/11 także przez `zsi`).
Szybkość: ok. 1 mln prostych iteracji/s (zależnie od programu).

Ograniczenia interpretera:
* `extern` (FFI) → błąd wykonania; użyj `--jit` lub `--native`.
* Runtime nie ma GC (ZAMM, aren): wartości przypisane do zmiennych (napisy, tablice) żyją do końca wywołania funkcji interpretowanego programu,
  więc długa pętla z dużą liczbą zapisów pamięciożernych wartości w jednej funkcji zużywa pamięć proporcjonalnie do zapisów. Takie programy uruchamiaj `--jit`/`--native`
  (np. test katastrofalnego backtrackingu w `tests/std/regex` przekracza 6 GB w interpreterze).
* Głęboka rekurencja zużywa stos procesu (limit 20000 poziomów wywołań IR).

## JIT (`--jit`)
`zsi --jit` używa LLVM ORC LLJIT przez bibliotekę `libzsllvm` (most do LLVM-C API; źródło: `Z-Sharp/runtime/llvm/zsllvm.c`, budowa: `Z-Sharp/scripts/build-zsllvm.sh`,
potem `ZS_LLVM_SHIM=.../libzsllvm.so`). Bez niej `--jit` kończy się kodem 3 i komunikatem (bez cichego fallbacku); `ZSI_JIT_FALLBACK=1` włącza awaryjne `--native`.
`ZSI_JIT=1` ustawia JIT jako tryb domyślny.

## Cache (`--native`)
Klucz: źródła programu i jego katalogu + wersja i stempel `zsc`. Cache: `ZSI_CACHE` lub `~/.cache/zsi`.
`zsc` znajdowany jest przez `--zsc`, `ZSC`, obok binarki `zsi`, potem `PATH`.
Kody wyjścia: kod programu; 1 błąd kompilacji/pliku/wykonania; 2 użycie; 3 brak zsc/LLVM (tylko `--jit`/`--native`/`--compile`).
`--legacy` (i pliki `.zbc`) uruchamiają stage0 (`ZSC0`) — tylko zgodność wsteczna.
Testy: `zsi tests/run.zsharp` (dawne `tests/run.sh` przepisane na Z#).
