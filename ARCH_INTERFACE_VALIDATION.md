# Standalone plugin interface migration

## Revisions

| Component | Revision used |
| --- | --- |
| RISCV-VP baseline and candidate parent | `8699156eba3b5bb0b0f2c1c17f2e2dcc5483f41a` |
| DBT-RISE-Core baseline, pinned by RISCV-VP and confirmed on upstream `main` | `625945600667cb1961caa386f9e66afedc158d1a` |
| DBT-RISE-Core candidate parent, confirmed on upstream `feature/standalone-plugins` | `92d475a30626cadd40420c928caf41f95fcbf0e9` |
| DBT-RISE-RISCV baseline and candidate parent | `e7ccc0dd98555c537c3034172d1f52890ad5df87` |
| SystemC Components | `2d26a07bb864e468328dff9cabc7a83d48cbf524` |
| VP-VIBES peripherals | `ff0c92f653bf17a8c8e832c47b55fe0716ee9b64` |
| Firmware BSP | `75505f214e68915906d5953b01ef0255cf90f285` |
| DBT-RISE-Plugins candidate parent | `222fdcef584ff55e02cad292d191cffead44e1c3` |
| RISCV CoreDSL ISA descriptions | `31e369407fca8cec836a4ba601ba1e736d8418d5` |
| SoftVector | `22787332251bf0688c732b0ffd43817ed6a04c0b` |
| TGC-GEN checkout supplying the TGC5C description | `7ad0e9e43137c1230704ffb7bf70c2e8580cc38f` |
| TGC-GEN CoreDSL ISA descriptions used for TGC5C | `1164510d86ca308af4c67f1ae9e5219cc530e104` |
| CoreDSL Generator 2.1.23, upstream `main` | `6c0bb5d0b6d19823f164a669cd6748be369513c6` |

The original comparison used the candidate Core and RISCV working-tree changes on the listed parents. The VP used its submodule sources, and the standalone RISCV build selected the same Core sources through `FETCHCONTENT_SOURCE_DIR_DBT_RISE_CORE_GIT`. Each probe was compiled against its host's matching headers.

The local `feature/standalone-plugins` branches now pin the following revisions.

| Component | Local revision |
| --- | --- |
| Core interface | `d4bf032315af09d45a9b9298f7d2fb3cc62dcb21` |
| RISCV delegate migration | `af8f254c99156f88d09b785aedc7677520779e52` |
| Plugins Core pin | `f997a4be4d7993a45ae8e3c2037f7c7bd5ccb5c5` |
| VP submodule pins | `17d086be00f6af039f0bfcc7abb728fc10066e82` |

Both standalone CMake projects pin this Core commit by full SHA. The VP records the Core and RISCV commits as submodule pointers. The plugins checkout remains an optional sibling directory inside the VP source tree. The local pin resolves from the remote after the Core branch is published.

## Review of the Core feature branch

The upstream branch contained four commits above the pinned baseline.

| Change | Review |
| --- | --- |
| `abcb415` and `92d475a`, [architecture contract](dbt-rise-core/src/iss/arch_if.h#L65) | The two pure virtual memory operations, forwarding overloads, and optional virtual hooks match the requested dispatch model. The change retains the SCC-free callback signature alias used by the SystemC wrapper, adds direct standard includes and documents the unknown-instruction result. The public destructor, trap, reset, register, phase, instrumentation and checkpoint operations retain their signatures. |
| `e9e0113`, [address types](dbt-rise-core/src/iss/vm_types.h#L121) | The explicit copy constructor omitted `val` and `space`, affecting postfix increment and copied addresses. The defaulted copy restores both fields and retains the existing assignment semantics. Constructor-parameter cleanup is retained. |
| `e9e0113`, [VM interface](dbt-rise-core/src/iss/vm_if.h#L38) | The direct `<cstdint>` include and comment correction are retained. |
| `e9e0113`, [plugin API](dbt-rise-core/src/iss/vm_plugin.h#L47) and [bit-field utility](dbt-rise-core/src/plugin_util.h#L26) | The SCC-free field operations and packed metadata layout are retained. The branch copy shared SCC's guard and utility names, so include order could select different definitions in the plugin and host. The helper is now Core-owned and the plugin's union declares its fields directly. |
| `81cd458`, [plugin instructions](dbt-rise-core/README.md#L14) | The loader example is retained with a C++17 implementation and the loader's `initPlugin` signature. The documentation describes how to configure the independent interface target and rebuild the host and plugins for the ABI change. |
| [CMake interface target](dbt-rise-core/plugin-interface/CMakeLists.txt) | The branch supplied source includes. The interface target supplies the canonical headers and C++17 settings independently of the full Core dependency graph. `dbt_rise_common.h` is checked in and requires no configuration-time generation. |

The [RISCV delegate implementation](dbt-rise-riscv/src/iss/arch/delegate_arch_if.h#L43) owns the four callbacks. Machine, machine/user, and machine/supervisor/user hart constructors bind their existing methods as delegate targets. Internal vector-table reads in the two affected harts continue to invoke those same targets directly. ISS, JIT, debugger and SystemC callers use the canonical architecture pointer. The two final address-object memory overrides retain delegate dispatch while the expanded read overload remains virtual.

## Regeneration and validation commands

CoreDSL Generator 2.1.23 was built from an isolated checkout of the current upstream `main`. In the command below, `CORE` is one of `RV32I RV32IMAC RV32GC RV32GCV RV64I RV64IMAC RV64GC RV64GCV TGC5C`. Select `gen_input/cores.core_desc` for the eight generic cores and `TGC-GEN/CoreDSL/TGC5C.core_desc` for TGC5C. Run once with each corresponding baseline and candidate template.

```sh
mvn --offline --no-transfer-progress -B -DskipTests package
java --add-opens=java.base/java.lang=ALL-UNNAMED -jar "$GENERATOR_JAR" \
    -c "$CORE" -b interp -r "$RISCV_SOURCE" \
    -m "$RISCV_SOURCE/gen_input/templates/CORENAME.h.gtl:$OUT_HEADER" "$INPUT"
```

All nine baseline headers matched the checked-in originals byte for byte. All nine candidate headers matched the updated checked-in output. The template's include and base class are the only regenerated changes.

The Release comparison used GCC 12.3, C++17, CMake 3.31.10, Conan 2.19.1, SystemC 3.0.1 and the same optimization flags. The snapshot for the baseline contained the VP-recorded Core and RISCV revisions. These commands were run for each matching source and build directory.

```sh
cmake --preset Release -B "$BUILD" -DUPDATE_EXTERNAL_PROJECT=OFF \
    -DDBT_RISE_RISCV_BUILD_SC_TESTS=ON -DGTest_DIR="$GTEST_DIR"
cmake --build "$BUILD" -j 12 --target riscv-vp riscv-sim
cmake --build "$BUILD" -j 8 --target sysc_tests
ctest --test-dir "$BUILD/dbt-rise-riscv" -N
ctest --test-dir "$BUILD/dbt-rise-riscv" --output-on-failure

cmake -S dbt-rise-core/tests/plugin-interface -B "$INTERFACE" -G Ninja \
    -DFETCHCONTENT_FULLY_DISCONNECTED=ON -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build "$INTERFACE"
ctest --test-dir "$INTERFACE" --output-on-failure
ninja -C "$INTERFACE" -t deps
ldd "$INTERFACE/libarch-interface-probe.so"

"$BUILD/dbt-rise-riscv/riscv-sim" -f dbt-rise-riscv/contrib/fw/hello-world/prebuilt/hello.elf \
    -p "$INTERFACE/libarch-interface-probe.so"
"$BUILD/src/riscv-vp" -f fw/hello-world/prebuilt/hello.elf \
    --plugin "$INTERFACE/libarch-interface-probe.so"
"$BUILD/src/riscv-vp" -f fw/hello-world/prebuilt/hello.elf \
    -p tb.top.core_complex.disable_dmi=true
```

The standalone AsmJit build used the RISCV Release preset with `WITH_ASMJIT=ON`, `WITH_LLVM=OFF`, `WITH_TCC=ON` and `DBT_RISE_RISCV_ENABLE_VECTOR=OFF`. The sanitizer build used `-fsanitize=address,undefined -fno-omit-frame-pointer` for both the standalone host and the independently built probe. Each standalone build explicitly selected its matching local Core and SCC trees. The RV64 PMP firmware used Clang 14 and LLD 14.

```sh
cmake -S "$RISCV_SOURCE" --preset Release -B "$STANDALONE" \
    -DFETCHCONTENT_SOURCE_DIR_DBT_RISE_CORE_GIT="$CORE_SOURCE" \
    -DFETCHCONTENT_SOURCE_DIR_SCC_GIT="$SCC_SOURCE" \
    -DCONAN_BUILD_PROFILE="$CONAN_PROFILE" \
    -DWITH_ASMJIT=ON -DWITH_LLVM=OFF -DWITH_TCC=ON -DDBT_RISE_RISCV_ENABLE_VECTOR=OFF
cmake --build "$STANDALONE" -j 10 --target riscv-sim
"$STANDALONE/riscv-sim" --isa '?'

clang --target=riscv64-unknown-elf -march=rv64gc -mabi=lp64 -mno-relax -nostdlib \
    -fuse-ld="$LLD" -I dbt-rise-riscv/contrib/fw -Wl,-Ttext=0x10000,--no-relax \
    -o "$PMP_ELF" "$PMP_SOURCE"
"$STANDALONE/riscv-sim" -f "$PMP_ELF" --isa rv64gc_mp_64 --backend interp
```

The baseline CTest fixture expected `Firmwares/hello-world/hello` under its source snapshot. It was supplied from the same standalone prebuilt ELF that the candidate CTest configuration references directly. GoogleTest was built separately from tag `v1.15.0`.

## Functional results

| Check | Result |
| --- | --- |
| Independent C++17 consumer | All eight public headers and support headers compiled as the first and only include of their own translation unit. The architecture regression passed. The compiler dependency list, link command and runtime dependency list contained no SCC. The configure path performed no dependency fetches. Core’s installed headers also compiled a probe that loaded successfully in the candidate ISS. |
| Release SystemC and standalone regressions | Baseline 9/9 and candidate 15/15. The candidate adds coverage for DMI-disabled execution, delegate rebinding, callback clearing and PC semantics, and the interpreter's absent, accepting and rejecting unknown-instruction handlers. The VP and SystemC suite exercised signal- and TLM-based core wrappers respectively. |
| Interpreter matrix | All 26 registered interpreter ISA/platform combinations ran the same load/store firmware on baseline and candidate, producing status 0 and identical instruction and cycle counts. The eight RV64 PMP scenarios from the checked-in test firmware produced identical exits, including the expected status 2 when PMP was absent. |
| Disassembly and VP transactions | 16,568 standalone and 7,016 VP disassembly records matched. The VP produced the same UART output, 7,015 retired instructions and stop time of 70.2 µs. TRACEALL captured matching TLM/DMI transaction records. The DMI-enabled run logged 8,637 DMI accesses and the disabled run logged zero. |
| SCC-free loadable probe | The rebuilt ISS and VP both registered the plugin, performed both VM reset overloads, verified the resulting next PC, queried instrumentation, ran firmware and destroyed the plugin. Pre- and post-instruction callback counts matched the separately built baseline probe. Each callback ran 16,568 times in the ISS and 7,016 times in the VP. |
| ASan and UBSan | Both sanitizers were enabled in the standalone ISS and the independently built probe. The RV32IMAC interpreter ran the same reset and firmware sequence and tore down with no diagnostics. |
| AsmJit standalone | All 16 registered ISA/platform combinations matched the baseline's exit status, guest instruction and code-block counts. The SCC-free probe passed both VM reset overloads and logged the same callback counts and teardown as the baseline probe. |
| Cached RISCOF architecture tests | Replayed 129 existing ELFs from TGC-COMPLIANCE `d26aedde40f4be65703d521062e2ccf62c148ce5` with the harness’s one-million-instruction and fetch limits. Baseline and candidate produced identical memory signatures, exit status, and counts in all 129 cases. Of these, 126 completed before the limit and three hit it on both revisions. |
| LLVM 19.1.7 standalone | Both versions built and exposed 14 LLVM factory registrations. A temporary copy of the runner selected their existing pipe-delimited keys directly because the stock CLI appends a colon-delimited backend. All 14 configurations reproduced a fault in generated code on both revisions. For RV32IMAC, GDB showed the same faulting instruction in the first JIT block, and the same result held without a plugin. Both probes successfully completed the reset checks before guest execution began. |

## Release performance

Both versions ran on the same host, pinned to logical CPU 35, with one warm-up per version followed by seven interleaved runs. Elapsed wall time includes process setup. The benchmark loop repeats the same basic blocks, so longer runs reduce the share of process and translation setup. Each workload completed the same guest instructions and cycles or translated blocks. The store/load loop checked its final counter before signalling successful exit through `tohost`.

| Workload | Guest instructions | Baseline median [min–max], s | Candidate median [min–max], s | Elapsed change |
| --- | ---: | ---: | ---: | ---: |
| Interpreter memory | 5,000,012 | 0.2214 [0.2207–0.2434] | 0.2236 [0.2221–0.2281] | +0.96% |
| Interpreter register control | 5,000,010 | 0.1851 [0.1847–0.1861] | 0.1870 [0.1866–0.1876] | +1.04% |
| VP memory, DMI on | 5,000,012 | 0.4830 [0.4739–0.4842] | 0.4718 [0.4661–0.4748] | −2.33% |
| VP memory, DMI off | 5,000,012 | 1.3383 [1.3043–1.3936] | 1.3138 [1.2893–1.6470] | −1.83% |
| AsmJit memory | 5,000,012 | 0.0597 [0.0593–0.0601] | 0.0630 [0.0625–0.0631] | +5.45% |
| AsmJit register control | 5,000,010 | 0.0243 [0.0240–0.0249] | 0.0251 [0.0247–0.0252] | +3.33% |
| AsmJit memory, longer run | 50,000,012 | 0.9055 [0.8135–1.0999] | 1.0198 [0.9621–1.0577] | +12.63% |
| AsmJit register control, longer run | 50,000,010 | 0.2287 [0.2250–0.2367] | 0.2503 [0.2326–0.2869] | +9.45% |

**The AsmJit memory workload crossed the proposed 5% investigation threshold in two runs.** Disassembly confirms one indirect delegate call in the baseline `read_mem4` and two indirect calls in the candidate through `iss::arch_if` and `delegate_arch_if`. One `perf stat` sample on the long memory workload recorded 3.108 billion cycles and 809.8 million branches for the baseline, and 3.249 billion cycles and 868.9 million branches for the candidate. The register control also slowed down, and the long-run timing ranges overlap, so the timings do not isolate the cost of the extra dispatch. Maintainer acceptance or a separate generic JIT helper investigation is pending.

The local CoreMark image issued an unsupported HTIF syscall on the baseline and stopped before running the benchmark. The table uses the fixed-workload kernels instead. The synthetic VP memory kernel was linked to the VP's mapped RAM at `0x30000000`.

Raw measurement CSVs and the fixture scripts are in [the isolated validation directory](/tmp/riscv-vp-standalone.ZETO7x). The [interpreter and VP data](/tmp/riscv-vp-standalone.ZETO7x/performance.csv), [AsmJit data](/tmp/riscv-vp-standalone.ZETO7x/performance-asmjit.csv) and [longer AsmJit data](/tmp/riscv-vp-standalone.ZETO7x/performance-asmjit-long.csv) retain each timed run.

## Validation of the local commits

Standalone builds from the committed Plugins and RISCV trees each fetched the exact pinned Core SHA through a command-scoped Git URL rewrite to the local repository. This exercised the default `GIT_TAG` lookup without requiring the Core branch to be published. Both Release builds succeeded. The standalone host and modules were built separately and then tested together.

| Plugin | Standalone result |
| --- | --- |
| Lua | Both pre- and post-instruction hooks reached 100 invocations, and the hello-world guest exited with status zero. |
| PC trace | The RV32IMAC YAML file enabled instruction timing. The guest exited with status zero and the plugin wrote 16,569 trace lines including the header. |
| Instruction analyzer | The plugin produced analysis output at shutdown after the hello-world guest exited with status zero. |
| Performance estimator | GDB observed a call to its instruction callback and the guest exited with status zero. |
| ThreadX trace | A bounded RV32 fixture supplied the required ThreadX symbols. The tracer emitted scheduler and kernel transitions, then read the current thread name via the canonical architecture memory API and logged `Smoke_Thread`. |

The rebuilt VP passed the same five module checks using its integrated plugin binaries. PC trace wrote 7,017 lines, both Lua hooks ran, the analyzer reported at shutdown, GDB reached the performance callback, and the ThreadX trace recorded `Smoke_Thread`. The VP build used the existing Conan zstd library and headers because the host lacked the system development headers. The rebuilt host passed all 15 RISCV CTest cases and the independent interface test passed again.

## Open validation and release items

- The original external plugin that prompted the migration was unavailable. The SCC-free probe covered its reset sequence, and the five available plugin modules passed the standalone and VP smoke checks above.
- The Release builds compiled the TCC helpers. Their ISA lists contained no runnable TCC registration. LLVM runtime and performance validation remain blocked by the shared baseline execution fault.
- The cached RISCOF replay compared the baseline and candidate directly. A fresh Sail reference run was unavailable, and the SystemC runs had no dedicated DMI invalidation case.
- The AsmJit memory slowdown requires maintainer review before release. Publishing the coordinated branches and rebuilding plugin binaries for distribution remain pending.
