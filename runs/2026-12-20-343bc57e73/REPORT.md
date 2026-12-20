# Charm++ and reconverse coverage

```
date: 2026-12-20 11:27:24 UTC
charm: 343bc57e73
reconverse: d007d38955
compiler: /usr/bin/clang++ (Ubuntu clang version 21.1.8 (6ubuntu1))
build: /home/runner/work/charm/charm/reconverse-linux-x86_64-clang
shapes: 1 2
```

Tiers run: ci (78 directories, 2439 s); all (36 directories, 321 s); ex (82 directories, 985 s).
Measured over 228 binaries (every test and example program built, plus libreconverse). Charm++ libraries are static: a source no program links does not count at all (see "Compiled sources absent from every binary").

## Headline

**Charm++, all files (src/ and generated .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 47364 / 106767 | 44.4% | 8059 / 29501 | 27.3% | 33200 / 77432 | 42.9% |
| ci+all | 48785 / 106814 | 45.7% | 8484 / 29503 | 28.8% | 34161 / 77489 | 44.1% |
| ci+all+ex | 49941 / 106814 | 46.8% | 9133 / 29503 | 31.0% | 34709 / 77494 | 44.8% |

**Charm++, hand-written files only (no .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 35681 / 62234 | 57.3% | 5963 / 19073 | 31.3% | 29284 / 57958 | 50.5% |
| ci+all | 36719 / 62281 | 59.0% | 6320 / 19075 | 33.1% | 30077 / 58015 | 51.8% |
| ci+all+ex | 37242 / 62281 | 59.8% | 6815 / 19075 | 35.7% | 30420 / 58019 | 52.4% |

**Reconverse (contrib/reconverse)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 5725 / 13514 | 42.4% | 589 / 1262 | 46.7% | 5936 / 12710 | 46.7% |
| ci+all | 5862 / 13514 | 43.4% | 608 / 1262 | 48.2% | 6074 / 12710 | 47.8% |
| ci+all+ex | 5894 / 13514 | 43.6% | 612 / 1262 | 48.5% | 6091 / 12710 | 47.9% |

**Charm++ and reconverse together, hand-written only**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 41406 / 75748 | 54.7% | 6552 / 20335 | 32.2% | 35220 / 70668 | 49.8% |
| ci+all | 42581 / 75795 | 56.2% | 6928 / 20337 | 34.1% | 36151 / 70725 | 51.1% |
| ci+all+ex | 43136 / 75795 | 56.9% | 7427 / 20337 | 36.5% | 36511 / 70729 | 51.6% |

`ck-convcore-summary` over the ci+all+ex lcov export (src/ck-core and contrib/reconverse/src, source paths only):

```
Summary ck (src/ck-core) (61 files):
	lines......: 70.5% (15904 of 22562 lines)
	functions..: 71.7% (1878 of 2620 functions)
Summary conv (contrib/reconverse/src) (51 files):
	lines......: 43.0% (5585 of 12979 lines)
	functions..: 49.4% (594 of 1203 functions)
```

## Per directory (ci+all+ex; ci for reference)

| directory | files | ci+all+ex lines covered / total | ci+all+ex % | ci lines covered / total | ci % |
|---|---|---|---|---|---|
| BUILD (generated in the build directory) | 2 | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| src/ck-core | 95 | 22322 / 42632 | 52.4% | 22153 / 42633 | 52.0% |
| src/ck-cp | 2 | 0 / 278 | 0.0% | 0 / 278 | 0.0% |
| src/ck-ldb | 85 | 13201 / 25717 | 51.3% | 13137 / 25717 | 51.1% |
| src/ck-perf | 17 | 2254 / 7607 | 29.6% | 2253 / 7607 | 29.6% |
| src/conv-ccs | 2 | 28 / 293 | 9.6% | 28 / 293 | 9.6% |
| src/conv-core | 10 | 965 / 4264 | 22.6% | 436 / 4216 | 10.3% |
| src/conv-ldb | 1 | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| src/conv-perf | 7 | 94 / 613 | 15.3% | 94 / 613 | 15.3% |
| src/libs/ck-libs/NDMeshStreamer | 6 | 909 / 2297 | 39.6% | 0 / 2297 | 0.0% |
| src/libs/ck-libs/allGather | 3 | 631 / 1470 | 42.9% | 0 / 1470 | 0.0% |
| src/libs/ck-libs/completion | 3 | 562 / 1143 | 49.2% | 562 / 1143 | 49.2% |
| src/libs/ck-libs/io | 7 | 2888 / 6593 | 43.8% | 2888 / 6593 | 43.8% |
| src/libs/ck-libs/metis | 40 | 2801 / 5878 | 47.7% | 2795 / 5878 | 47.6% |
| src/util | 27 | 3283 / 8017 | 41.0% | 3015 / 8017 | 37.6% |
| contrib/reconverse/include | 8 | 278 / 437 | 63.6% | 262 / 437 | 60.0% |
| contrib/reconverse/src | 51 | 5616 / 13077 | 42.9% | 5463 / 13077 | 41.8% |

### Per file: src/ck-core

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| CkArray.decl.h [gen] | 201 / 482 | 41.7% | 203 / 482 | 42.1% |
| CkArray.def.h [gen] | 672 / 2216 | 30.3% | 672 / 2216 | 30.3% |
| CkCallback.decl.h [gen] | 53 / 187 | 28.3% | 53 / 187 | 28.3% |
| CkCallback.def.h [gen] | 260 / 846 | 30.7% | 260 / 846 | 30.7% |
| CkCheckpoint.decl.h [gen] | 92 / 314 | 29.3% | 92 / 314 | 29.3% |
| CkCheckpoint.def.h [gen] | 327 / 909 | 36.0% | 327 / 909 | 36.0% |
| CkCheckpointStatus.decl.h [gen] | 3 / 12 | 25.0% | 3 / 12 | 25.0% |
| CkCheckpointStatus.def.h [gen] | 4 / 39 | 10.3% | 4 / 39 | 10.3% |
| CkDyn.decl.h [gen] | 67 / 198 | 33.8% | 67 / 198 | 33.8% |
| CkDyn.def.h [gen] | 346 / 1110 | 31.2% | 346 / 1110 | 31.2% |
| CkFutures.decl.h [gen] | 38 / 177 | 21.5% | 38 / 177 | 21.5% |
| CkFutures.def.h [gen] | 116 / 238 | 48.7% | 116 / 238 | 48.7% |
| CkLocation.decl.h [gen] | 188 / 1612 | 11.7% | 191 / 1612 | 11.8% |
| CkLocation.def.h [gen] | 885 / 2082 | 42.5% | 887 / 2082 | 42.6% |
| CkMarshall.decl.h [gen] | 4 / 13 | 30.8% | 4 / 13 | 30.8% |
| CkMarshall.def.h [gen] | 40 / 55 | 72.7% | 40 / 55 | 72.7% |
| CkMemCheckpoint.decl.h [gen] | 0 / 412 | 0.0% | 0 / 412 | 0.0% |
| CkMemCheckpoint.def.h [gen] | 0 / 2544 | 0.0% | 0 / 2544 | 0.0% |
| CkMulticast.decl.h [gen] | 88 / 257 | 34.2% | 88 / 257 | 34.2% |
| CkMulticast.def.h [gen] | 509 / 1970 | 25.8% | 509 / 1970 | 25.8% |
| CkReduction.decl.h [gen] | 135 / 587 | 23.0% | 135 / 587 | 23.0% |
| CkReduction.def.h [gen] | 265 / 741 | 35.8% | 265 / 741 | 35.8% |
| CkSyncBarrier.decl.h [gen] | 40 / 161 | 24.8% | 40 / 161 | 24.8% |
| CkSyncBarrier.def.h [gen] | 137 / 390 | 35.1% | 137 / 390 | 35.1% |
| XArraySectionReducer.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| charm++.h | 226 / 435 | 52.0% | 239 / 435 | 54.9% |
| charm.h | 52 / 56 | 92.9% | 52 / 56 | 92.9% |
| ck.C | 1419 / 1760 | 80.6% | 1427 / 1760 | 81.1% |
| ck.h | 72 / 102 | 70.6% | 72 / 102 | 70.6% |
| ckarray.C | 1146 / 1482 | 77.3% | 1148 / 1482 | 77.5% |
| ckarray.h | 278 / 369 | 75.3% | 278 / 369 | 75.3% |
| ckarrayindex.h | 195 / 244 | 79.9% | 196 / 244 | 80.3% |
| ckarrayoptions.C | 176 / 179 | 98.3% | 176 / 179 | 98.3% |
| ckarrayoptions.h | 123 / 167 | 73.7% | 123 / 167 | 73.7% |
| ckcallback-ccs.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| ckcallback.C | 420 / 464 | 90.5% | 420 / 464 | 90.5% |
| ckcallback.h | 199 / 232 | 85.8% | 199 / 232 | 85.8% |
| ckcheckpoint.C | 542 / 627 | 86.4% | 542 / 627 | 86.4% |
| ckcheckpoint.h | 7 / 8 | 87.5% | 7 / 8 | 87.5% |
| ckcoro.h | 863 / 926 | 93.2% | 863 / 926 | 93.2% |
| ckcoro_core.h | 67 / 94 | 71.3% | 67 / 94 | 71.3% |
| ckdyn-impl.h | 11 / 11 | 100.0% | 11 / 11 | 100.0% |
| ckdyn.C | 1956 / 2444 | 80.0% | 1956 / 2444 | 80.0% |
| ckdyn.h | 7 / 7 | 100.0% | 7 / 7 | 100.0% |
| ckfutures.C | 334 / 354 | 94.4% | 334 / 354 | 94.4% |
| ckfutures.h | 73 / 79 | 92.4% | 73 / 79 | 92.4% |
| cklocation.C | 2780 / 3268 | 85.1% | 2801 / 3268 | 85.7% |
| cklocation.h | 176 / 192 | 91.7% | 176 / 192 | 91.7% |
| cklocnode.C | 376 / 445 | 84.5% | 376 / 445 | 84.5% |
| cklocnode.h | 13 / 14 | 92.9% | 13 / 14 | 92.9% |
| cklocrec.h | 18 / 18 | 100.0% | 18 / 18 | 100.0% |
| ckmarshall.h | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| ckmemcheckpoint.C | 4 / 682 | 0.6% | 4 / 682 | 0.6% |
| ckmemcheckpoint.h | 0 / 66 | 0.0% | 0 / 66 | 0.0% |
| ckmessage.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| ckmigratable.h | 7 / 14 | 50.0% | 7 / 14 | 50.0% |
| ckmulticast.C | 892 / 1044 | 85.4% | 896 / 1044 | 85.8% |
| ckmulticast.h | 10 / 11 | 90.9% | 10 / 11 | 90.9% |
| ckobjQ.h | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| ckpersistent-impl.h | 0 / 31 | 0.0% | 0 / 31 | 0.0% |
| ckpersistent.C | 136 / 2674 | 5.1% | 136 / 2674 | 5.1% |
| ckpersistent.h | 1 / 25 | 4.0% | 1 / 25 | 4.0% |
| ckrdma.C | 1457 / 1596 | 91.3% | 1474 / 1596 | 92.4% |
| ckrdma.h | 102 / 115 | 88.7% | 103 / 115 | 89.6% |
| ckreduction.C | 1129 / 1523 | 74.1% | 1157 / 1523 | 76.0% |
| ckreduction.h | 71 / 110 | 64.5% | 73 / 110 | 66.4% |
| ckrescale.C | 18 / 108 | 16.7% | 18 / 108 | 16.7% |
| ckrescale.h | 1 / 4 | 25.0% | 1 / 4 | 25.0% |
| cksection.h | 28 / 33 | 84.8% | 28 / 33 | 84.8% |
| ckstream.h | 9 / 65 | 13.8% | 43 / 65 | 66.2% |
| cksyncbarrier.C | 161 / 167 | 96.4% | 161 / 167 | 96.4% |
| cksyncbarrier.h | 25 / 27 | 92.6% | 25 / 27 | 92.6% |
| debug-charm.C | 1 / 8 | 12.5% | 1 / 8 | 12.5% |
| debug-charm.h | 0 / 5 | 0.0% | 0 / 5 | 0.0% |
| debug-message.C | 44 / 105 | 41.9% | 44 / 105 | 41.9% |
| envelope.h | 205 / 226 | 90.7% | 205 / 226 | 90.7% |
| init.C | 755 / 942 | 80.1% | 755 / 942 | 80.1% |
| init.h | 89 / 100 | 89.0% | 89 / 100 | 89.0% |
| main.C | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| middle-conv.h | 27 / 43 | 62.8% | 27 / 43 | 62.8% |
| mpi-interoperate.C | 88 / 201 | 43.8% | 88 / 201 | 43.8% |
| msgalloc.C | 104 / 109 | 95.4% | 104 / 109 | 95.4% |
| objid.h | 25 / 30 | 83.3% | 25 / 30 | 83.3% |
| qd.C | 156 / 181 | 86.2% | 156 / 181 | 86.2% |
| qd.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| readonly.h | 41 / 47 | 87.2% | 41 / 47 | 87.2% |
| register.C | 91 / 128 | 71.1% | 94 / 128 | 73.4% |
| register.h | 55 / 84 | 65.5% | 62 / 83 | 74.7% |
| sdag.C | 10 / 14 | 71.4% | 11 / 14 | 78.6% |
| sdag.h | 146 / 204 | 71.6% | 166 / 204 | 81.4% |
| stats.h | 31 / 71 | 43.7% | 31 / 71 | 43.7% |
| waitqd.C | 32 / 32 | 100.0% | 32 / 32 | 100.0% |
| waitqd.decl.h [gen] | 20 / 42 | 47.6% | 20 / 42 | 47.6% |
| waitqd.def.h [gen] | 79 / 113 | 69.9% | 79 / 113 | 69.9% |
| waitqd.h | 1 / 1 | 100.0% | 1 / 1 | 100.0% |

### Per file: contrib/reconverse/src

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| backtrace.cpp | 50 / 83 | 60.2% | 50 / 83 | 60.2% |
| barrier.h | 11 / 18 | 61.1% | 11 / 18 | 61.1% |
| ccs/ccs-auth.cpp | 17 / 137 | 12.4% | 17 / 137 | 12.4% |
| ccs/ccs-client.cpp | 96 / 244 | 39.3% | 96 / 244 | 39.3% |
| ccs/ccs-server.cpp | 114 / 292 | 39.0% | 114 / 292 | 39.0% |
| ccs/conv-ccs.cpp | 135 / 297 | 45.5% | 135 / 297 | 45.5% |
| ccs/middle-ccs.cpp | 33 / 79 | 41.8% | 33 / 79 | 41.8% |
| ccs/sockRoutines.cpp | 203 / 448 | 45.3% | 203 / 448 | 45.3% |
| cldb.cpp | 13 / 16 | 81.2% | 13 / 16 | 81.2% |
| cldb.rand.cpp | 127 / 138 | 92.0% | 127 / 138 | 92.0% |
| cmi-shmem-common.h | 33 / 91 | 36.3% | 33 / 91 | 36.3% |
| cmirdmautils.cpp | 87 / 93 | 93.5% | 91 / 93 | 97.8% |
| cmishm.cpp | 8 / 167 | 4.8% | 8 / 167 | 4.8% |
| cmishmem.cpp | 58 / 451 | 12.9% | 58 / 451 | 12.9% |
| collectives.cpp | 484 / 540 | 89.6% | 484 / 540 | 89.6% |
| comm_backend/comm_backend_internal.cpp | 146 / 221 | 66.1% | 146 / 221 | 66.1% |
| comm_backend/comm_backend_internal.h | 2 / 36 | 5.6% | 2 / 36 | 5.6% |
| comm_backend/lci/comm_backend_lci.cpp | 634 / 955 | 66.4% | 634 / 955 | 66.4% |
| comm_backend/lci/comm_backend_lci.h | 9 / 17 | 52.9% | 9 / 17 | 52.9% |
| conv-conds.cpp | 135 / 146 | 92.5% | 140 / 146 | 95.9% |
| conv-rdma.cpp | 339 / 549 | 61.7% | 363 / 549 | 66.1% |
| conv-region-attach.cpp | 20 / 392 | 5.1% | 20 / 392 | 5.1% |
| conv-region-device-native.cpp | 0 / 1 | 0.0% | 0 / 1 | 0.0% |
| conv-region-device.cpp | 38 / 490 | 7.8% | 38 / 490 | 7.8% |
| conv-region-internal.h | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| conv-region-shm.cpp | 17 / 589 | 2.9% | 17 / 589 | 2.9% |
| conv-region.cpp | 99 / 1821 | 5.4% | 99 / 1821 | 5.4% |
| conv-taskq.cpp | 0 / 49 | 0.0% | 0 / 49 | 0.0% |
| conv-topology.cpp | 238 / 363 | 65.6% | 238 / 363 | 65.6% |
| convcore.cpp | 938 / 1639 | 57.2% | 952 / 1639 | 58.1% |
| converse_internal.h | 6 / 18 | 33.3% | 6 / 18 | 33.3% |
| cpuaffinity.cpp | 14 / 37 | 37.8% | 18 / 37 | 48.6% |
| futures.cpp | 4 / 70 | 5.7% | 4 / 70 | 5.7% |
| memory_usage.cpp | 30 / 71 | 42.3% | 30 / 71 | 42.3% |
| mempool.C | 370 / 489 | 75.7% | 370 / 489 | 75.7% |
| mempool.h | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| msgmgr.cpp | 0 / 91 | 0.0% | 0 / 91 | 0.0% |
| persist-comm.cpp | 35 / 424 | 8.3% | 35 / 424 | 8.3% |
| queue.h | 152 / 183 | 83.1% | 152 / 183 | 83.1% |
| queueing.cpp | 87 / 102 | 85.3% | 87 / 102 | 85.3% |
| random.cpp | 7 / 14 | 50.0% | 8 / 14 | 57.1% |
| rescale/rescale.cpp | 8 / 34 | 23.5% | 8 / 34 | 23.5% |
| scheduler.cpp | 83 / 103 | 80.6% | 83 / 103 | 80.6% |
| scheduler.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| scheduler_old.cpp | 0 / 237 | 0.0% | 0 / 237 | 0.0% |
| scheduler_randomized.cpp | 76 / 76 | 100.0% | 76 / 76 | 100.0% |
| scheduler_registered.cpp | 85 / 92 | 92.4% | 85 / 92 | 92.4% |
| scheduler_registry.cpp | 51 / 96 | 53.1% | 51 / 96 | 53.1% |
| scheduler_take.h | 59 / 59 | 100.0% | 59 / 59 | 100.0% |
| threads.cpp | 282 / 480 | 58.8% | 383 / 480 | 79.8% |
| uFcontext.h | 20 / 20 | 100.0% | 20 / 20 | 100.0% |

### Lowest 30 files with more than 100 lines (ci+all+ex)

| file | lines covered / total | % |
|---|---|---|
| contrib/reconverse/src/scheduler_old.cpp | 0 / 237 | 0.0% |
| src/ck-core/CkMemCheckpoint.decl.h [gen] | 0 / 412 | 0.0% |
| src/ck-core/CkMemCheckpoint.def.h [gen] | 0 / 2544 | 0.0% |
| src/ck-cp/PathHistory.decl.h [gen] | 0 / 182 | 0.0% |
| src/ck-perf/TraceControlPoints.decl.h [gen] | 0 / 137 | 0.0% |
| src/ck-perf/trace-controlPoints.C | 0 / 137 | 0.0% |
| src/libs/ck-libs/metis/libmetis/mincover.c | 0 / 161 | 0.0% |
| src/libs/ck-libs/metis/libmetis/separator.c | 0 / 106 | 0.0% |
| src/libs/ck-libs/metis/libmetis/sfm.c | 0 / 421 | 0.0% |
| src/util/simd.h | 0 / 161 | 0.0% |
| src/ck-core/ckmemcheckpoint.C | 4 / 682 | 0.6% |
| src/ck-ldb/DiffusionCostModel.C | 3 / 110 | 2.7% |
| contrib/reconverse/src/conv-region-shm.cpp | 17 / 589 | 2.9% |
| src/conv-perf/traceCore.C | 13 / 355 | 3.7% |
| src/conv-perf/charmProjections.C | 7 / 160 | 4.4% |
| contrib/reconverse/src/cmishm.cpp | 8 / 167 | 4.8% |
| src/ck-core/ckpersistent.C | 136 / 2674 | 5.1% |
| contrib/reconverse/src/conv-region-attach.cpp | 20 / 392 | 5.1% |
| contrib/reconverse/src/conv-region.cpp | 99 / 1821 | 5.4% |
| contrib/reconverse/src/conv-region-device.cpp | 38 / 490 | 7.8% |
| contrib/reconverse/src/persist-comm.cpp | 35 / 424 | 8.3% |
| src/conv-core/memory-gnu-internal.C | 171 / 1851 | 9.2% |
| src/conv-ccs/ccs-builtins.C | 28 / 292 | 9.6% |
| src/ck-ldb/GreedyCentralLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-ldb/MetisLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-ldb/RecBipartLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-core/CkLocation.decl.h [gen] | 191 / 1612 | 11.8% |
| src/libs/ck-libs/metis/libmetis/debug.c | 36 / 303 | 11.9% |
| contrib/reconverse/src/ccs/ccs-auth.cpp | 17 / 137 | 12.4% |
| contrib/reconverse/src/cmishmem.cpp | 58 / 451 | 12.9% |

## Compiled sources absent from every binary

116 of 263 source files the build compiles (from the CMake DependInfo.cmake lists; LCI and src/xlat-i, the host tool charmxi, left out) appear in no measured binary, either because no program links them or because they hold no instrumentable code in this configuration. They are in no denominator above.

```
BUILD/CMakeFiles/FortranCInterface/symbols/MYMODULE_mp_MYSUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MYSUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MY_MODULE_mp_MY_SUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MY_SUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/_QMmy_modulePmy_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/_QMmymodulePmysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__module_my_module_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__module_mymodule_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__my_module_MOD_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__my_module_NMOD_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__my_module__my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__mymodule_MOD_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__mymodule_NMOD_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__mymodule__mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_moduleSmy_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_module_MP_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_module_mp_my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_module_my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_subSmy_module_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub__.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymoduleSmysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_MP_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_mp_mysub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_mysub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysubSmymodule_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysub_.c
BUILD/include/commitid.C
contrib/reconverse/tools/coordinator/coordinator.cpp
src/ck-core/ckIgetControl.C
src/ck-core/ckdevicechannel.C
src/ck-core/ckrdmadevice.C
src/ck-core/mpi-mainmodule.C
src/ck-cp/API-generator/cp_effects.C
src/ck-cp/arrayRedistributor.C
src/ck-cp/controlPoints.C
src/ck-cp/pathHistory.C
src/ck-ldb/EveryLB.C
src/ck-ldb/HybridBaseLB.C
src/ck-ldb/LButil.C
src/ck-ldb/Refiner.C
src/ck-ldb/RefinerTemp.C
src/ck-ldb/ScotchLB.C
src/ck-ldb/TempAwareRefineLB.C
src/ck-ldb/ckset.C
src/ck-ldb/lbdbf.C
src/ck-perf/trace-converse.C
src/ck-perf/trace-counter.C
src/ck-perf/trace-memory.C
src/ck-perf/trace-projector.C
src/ck-perf/trace-simple.C
src/ck-perf/trace-summary.C
src/ck-perf/tracec.C
src/ck-perf/tracef.C
src/ck-pics/picsautoperf.C
src/ck-pics/picsautoperfAPI.C
src/ck-pics/picsdecisiontree.C
src/ck-pics/picstreenode.C
src/ck-pics/trace-perf.C
src/conv-perf/converseProjections.C
src/conv-perf/machineProjections.C
src/libs/ck-libs/ckloop/CkLoop.C
src/libs/ck-libs/dummy/ckdummy.C
src/libs/ck-libs/metis/GKlib/b64.c
src/libs/ck-libs/metis/GKlib/blas.c
src/libs/ck-libs/metis/GKlib/csr.c
src/libs/ck-libs/metis/GKlib/evaluate.c
src/libs/ck-libs/metis/GKlib/fkvkselect.c
src/libs/ck-libs/metis/GKlib/fs.c
src/libs/ck-libs/metis/GKlib/getopt.c
src/libs/ck-libs/metis/GKlib/gkregex.c
src/libs/ck-libs/metis/GKlib/graph.c
src/libs/ck-libs/metis/GKlib/htable.c
src/libs/ck-libs/metis/GKlib/io.c
src/libs/ck-libs/metis/GKlib/itemsets.c
src/libs/ck-libs/metis/GKlib/omp.c
src/libs/ck-libs/metis/GKlib/pdb.c
src/libs/ck-libs/metis/GKlib/pqueue.c
src/libs/ck-libs/metis/GKlib/rw.c
src/libs/ck-libs/metis/GKlib/seq.c
src/libs/ck-libs/metis/GKlib/sort.c
src/libs/ck-libs/metis/GKlib/string.c
src/libs/ck-libs/metis/GKlib/tokenizer.c
src/libs/ck-libs/metis/GKlib/util.c
src/libs/ck-libs/metis/libmetis/compress.c
src/libs/ck-libs/metis/libmetis/contig.c
src/libs/ck-libs/metis/libmetis/frename.c
src/libs/ck-libs/metis/libmetis/kmetis.c
src/libs/ck-libs/metis/libmetis/kwayfm.c
src/libs/ck-libs/metis/libmetis/kwayrefine.c
src/libs/ck-libs/metis/libmetis/mesh.c
src/libs/ck-libs/metis/libmetis/meshpart.c
src/libs/ck-libs/metis/libmetis/minconn.c
src/libs/ck-libs/metis/libmetis/mmd.c
src/libs/ck-libs/metis/libmetis/ometis.c
src/libs/ck-libs/metis/libmetis/parmetis.c
src/libs/ck-libs/metis/libmetis/stat.c
src/libs/ck-libs/tcharm/compat_es.c
src/libs/ck-libs/tcharm/compat_funs.c
src/libs/ck-libs/tcharm/compat_fus.c
src/libs/ck-libs/tcharm/compat_ns.c
src/libs/ck-libs/tcharm/compat_regmm.c
src/libs/ck-libs/tcharm/compat_uns.c
src/libs/ck-libs/tcharm/compat_us.c
src/libs/ck-libs/tcharm/tcharm.C
src/libs/ck-libs/tcharm/tcharmmain.C
src/util/ckdll.C
src/util/ckimage.C
src/util/ckregex.C
src/util/cmirdmautils.C
src/util/crc32.C
src/util/pup_cmialloc.C
src/util/pup_paged.C
src/util/pup_toNetwork4.C
```

## Tests that ran nothing

A passing `make test` run that wrote no profile: the target started no program, or testrun skipped every run for this process count. These pass in CI without testing anything.

| tier | directory | run | reason |
|---|---|---|---|
| ci | tests/charm++/cxx_standard | run1p | ran nothing: the test target started no program |
| ci | tests/charm++/cxx_standard | run2p | ran nothing: the test target started no program |
| ci | tests/charm++/dynamic_insertion_deletion | run2p | ran nothing: testrun skipped every run (PEs not divisible by 2) |
| ci | tests/util/rangeheap | run1p | ran nothing: the test target started no program |
| ci | tests/util/rangeheap | run2p | ran nothing: the test target started no program |
| all | tests/charm++/collide | run1p | ran nothing: the test target started no program |
| all | tests/charm++/collide | run2p | ran nothing: the test target started no program |
| all | tests/campi | run1p | ran nothing: the test target started no program |
| all | tests/campi | run2p | ran nothing: the test target started no program |

## Test outcomes

Outcome (wall seconds). A run that fails or times out writes no profile, so its partial execution is not counted.

### Tier ci (78 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/charm++/megatest | ok (99) | pass (3) | pass (6) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/simplearrayhello | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/cxx_standard | ok (1) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/charm++/ckdyn | ok (9) | pass (9) | pass (18) |  |
| tests/charm++/anytime_migration | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/amr_1d_simple | ok (5) | pass (1) | pass (2) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/dynamic_insertion | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/dynamic_insertion_deletion | ok (6) | pass (0) | pass (0) | run2p: ran nothing: testrun skipped every run (PEs not divisible by 2) |
| tests/charm++/member_insert | ok (5) | pass (2) | pass (3) |  |
| tests/charm++/objid_insert | ok (6) | pass (2) | pass (9) |  |
| tests/charm++/objid_wide | ok (6) | pass (37) | pass (72) |  |
| tests/charm++/objid_migrate6 | ok (6) | pass (1) | pass (7) |  |
| tests/charm++/objid_loctable | ok (5) | pass (1) | pass (4) |  |
| tests/charm++/objid_recreate | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/objid_detour | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/objid_bindasync | ok (6) | pass (1) | pass (7) |  |
| tests/charm++/objid_boundmany | ok (5) | pass (5) | pass (13) |  |
| tests/charm++/objid_homebuffer | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/io_sessions | ok (5) | pass (9) | pass (8) |  |
| tests/charm++/io_post_tag | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/io_serveread | ok (5) | pass (4) | pass (17) |  |
| tests/charm++/groupdep_creator | ok (5) | pass (1) | pass (6) |  |
| tests/charm++/objid_boundrecreate | ok (6) | pass (0) | pass (1) |  |
| tests/charm++/anytime_bcastred | ok (5) | pass (1) | pass (3) |  |
| tests/charm++/objloads | ok (5) | pass (12) | pass (13) |  |
| tests/charm++/delegation/multicast | ok (5) | pass (1) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/atsync_reduction | ok (6) | pass (4) | pass (19) |  |
| tests/charm++/migrate_hooks | ok (6) | pass (1) | pass (4) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/threaded_redn | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/bcast_copies | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/reduction_migrate_ahead | ok (5) | pass (0) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/reduction_empty_kid | ok (5) | pass (2) | pass (13) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/reduction_while_inserting | ok (5) | pass (1) | pass (6) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/immigrate_before_array | ok (5) | pass (5) | pass (5) |  |
| tests/charm++/bcast_epoch_wrap | ok (5) | pass (12) | pass (31) |  |
| tests/charm++/section_migrate | ok (6) | pass (5) | pass (25) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/mcast_remote | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/load_balancing/migrate_then_atsync | ok (6) | pass (7) | pass (17) |  |
| tests/charm++/load_balancing/lbsweep | ok (6) | pass (33) | pass (102) |  |
| tests/charm++/load_balancing/meta_lb_test | ok (6) | pass (7) | pass (33) |  |
| tests/charm++/load_balancing/async_arrival | ok (6) | pass (11) | pass (57) |  |
| tests/charm++/load_balancing/ckpt_async | ok (5) | pass (1) | pass (7) |  |
| tests/charm++/xarray_section_reduction | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/jacobi3d-coro | ok (8) | pass (2) | pass (7) |  |
| tests/charm++/ckcoro | ok (20) | pass (2) | pass (9) |  |
| tests/charm++/sparse-coro | ok (7) | pass (1) | pass (3) |  |
| tests/charm++/ckpt_restart | ok (16) | pass (10) | pass (18) |  |
| tests/charm++/ckpt_inflight | ok (5) | pass (4) | pass (13) |  |
| tests/charm++/restart_manual_lb | ok (6) | pass (1) | pass (5) |  |
| tests/charm++/arraymap_insert_abort | ok (5) | pass (2) | pass (12) |  |
| tests/charm++/qd | ok (12) | pass (7) | pass (13) |  |
| tests/charm++/within_node_bcast | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/nodegroup_lookup | ok (6) | pass (1) | pass (2) |  |
| tests/charm++/zerocopy/zerocopy_with_qd | ok (6) | pass (12) | pass (11) |  |
| tests/charm++/zerocopy/direct_api | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/zerocopy/large_bcast | ok (5) | pass (2) | pass (4) |  |
| tests/charm++/zerocopy/bcast_nonzero_root | ok (5) | pass (4) | pass (8) |  |
| tests/charm++/zerocopy/dereg_and_nodereg | ok (5) | pass (1) | pass (3) |  |
| tests/charm++/zerocopy/zc_post_async | ok (49) | pass (20) | pass (41) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/zerocopy/pup_buffer | ok (5) | pass (14) | pass (5) |  |
| tests/charm++/zerocopy/pup_buffer_empty | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/zerocopy/chare_post | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/zerocopy/zc_send_noleak | ok (5) | pass (1) | pass (3) |  |
| tests/charm++/zerocopy/zc_post_noleak | ok (5) | pass (5) | pass (4) |  |
| tests/charm++/zerocopy/zc_post_demand | ok (5) | pass (1) | pass (4) |  |
| tests/charm++/zerocopy/readonly_zc | ok (5) | pass (20) | pass (21) |  |
| tests/charm++/zerocopy/zc_post_rules | ok (8) | pass (40) | pass (53) |  |
| tests/charm++/zerocopy/zc_bcast_abort | ok (6) | pass (8) | pass (9) |  |
| tests/charm++/bcast_zcpup | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/proxy_delctor | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/bcast_priority | ok (6) | pass (1) | pass (3) |  |
| tests/util/rangeheap | ok (1) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/charm++/persistent | ok (81) | TIMEOUT (300) | TIMEOUT (300) | run1p: region_errors past_piece passed (exit 134); run2p: region_errors past_piece passed (exit 134) |
| tests/charm++/array_destroy_qd | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/expedited_self | ok (6) | pass (0) | pass (3) |  |
| tests/charm++/rescale | ok (13) | pass (1) | pass (1) |  |
| examples/charm++/user-driven-interop | ok (10) | pass (3) | pass (4) |  |
| examples/charm++/hello/local | ok (6) | pass (0) | pass (1) |  |

Counts: build ok: 78, run1p TIMEOUT: 1, run1p pass: 77, run2p TIMEOUT: 1, run2p pass: 77

### Tier all (36 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/util | ok (2) | pass (0) | pass (1) |  |
| tests/charm++/alignment | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/migratable_threads | ok (5) | pass (0) | pass (0) |  |
| tests/charm++/provisioning | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/load_balancing/lb_test | ok (9) | pass (1) | pass (3) |  |
| tests/charm++/load_balancing/periodic_lb_broadcast_test | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/load_balancing/lb_userdata_test | ok (8) | pass (1) | pass (1) |  |
| tests/charm++/load_balancing/memcontract | ok (5) | pass (0) | pass (0) |  |
| tests/charm++/delegation/1darray | ok (6) | pass (0) | pass (1) |  |
| tests/charm++/sdag | ok (6) | pass (1) | pass (1) |  |
| tests/charm++/ckAllocSysMsgTest | ok (5) | pass (2) | pass (5) |  |
| tests/charm++/method_templates | ok (7) | pass (0) | pass (2) |  |
| tests/charm++/demand_creation | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/createhere_race | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/startupTest | ok (6) | pass (6) | pass (8) |  |
| tests/charm++/topology | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/io | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/sparse | ok (6) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting1D | ok (8) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting2D | ok (8) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting3D | ok (8) | pass (0) | pass (1) |  |
| tests/charm++/partitions | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/charmxi_parsing | ok (25) | pass (2) | pass (7) |  |
| tests/charm++/zerocopy/nocopy_empty | ok (5) | pass (2) | pass (2) |  |
| tests/charm++/zerocopy/zc_post_exclusive | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/periodic | ok (5) | pass (7) | pass (7) |  |
| tests/charm++/bombard | ok (5) | pass (1) | pass (3) |  |
| tests/charm++/varTRAM | ok (6) | pass (1) | pass (1) |  |
| tests/charm++/amr_1d_random | ok (5) | pass (1) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/unbounded_migration | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/objid_home | ok (6) | FAIL(rc=2) (0) | FAIL(rc=2) (3) | run1p: /usr/lib/gcc/x86_64-linux-gnu/15/../../../../include/c++/15/bits/stl_vector.h:1263: reference std::vector<long>::operator[](size_type) [_Tp = long, _Alloc = std::allocator<long>]: Assertion '__n < thi; run2p: /usr/lib/gcc/x86_64-linux-gnu/15/../../../../include/c++/15/bits/stl_vector.h:1263: reference std::vector<long>::operator[](size_type) [_Tp = long, _Alloc = std::allocator<long>]: Assertion '__n < thi |
| tests/charm++/objid_sections | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/objid_bound | ok (6) | pass (1) | pass (3) |  |
| tests/charm++/objid_tranche | ok (6) | pass (0) | pass (4) |  |
| tests/charm++/collide | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/campi | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |

Counts: build ok: 36, run1p FAIL: 1, run1p pass: 35, run2p FAIL: 1, run2p pass: 35

Directories with a test target that no aggregator Makefile reaches (not run in tier all): tests/campi/abort, tests/campi/calls, tests/campi/comms, tests/campi/jacobi3d, tests/campi/migrate, tests/campi/neighbor, tests/campi/pingpong, tests/campi/until, tests/charm++/cuda/d2dtest, tests/charm++/cuda/gpumigrate, tests/charm++/cuda/hapitest, tests/charm++/cuda/migmanifest, tests/charm++/cuda/persistent, tests/charm++/load_balancing/lb_test/predictor, tests/charm++/memckpt_rollback, tests/charm++/mpi-interop, tests/charm++/python, tests/charm++/randomTRAM3D, tests/charm++/zerocopy/large_p2p

### Tier ex (82 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| examples/charm++/allGather | ok (6) | pass (16) | pass (19) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| examples/charm++/allToAll | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/array_map | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/ckcallback | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/cksequence | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/completion | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/fib | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/fib-coro | ok (7) | pass (0) | pass (3) |  |
| examples/charm++/groupsection | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/heat1d-coro | ok (8) | pass (0) | pass (4) |  |
| examples/charm++/hello/3darray | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/hello/fancyarray | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/darray | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/dgroup | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/group | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/hello/stl_array | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/sdag | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/4darray | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/hello/nodegroup | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/1darray | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/hello/xarraySection | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/immediateEntryMethod | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/integrate | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/integratePUPable | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/integrateArray | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/jacobi2d-1d-decomposition | ok (6) | pass (0) | pass (2) |  |
| examples/charm++/jacobi2d-2d-decomposition | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/jacobi3d-2d-decomposition | ok (6) | pass (0) | pass (2) |  |
| examples/charm++/kmeans | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/leanmd | ok (13) | pass (28) | pass (10) |  |
| examples/charm++/leanmd-coro | ok (18) | pass (70) | pass (18) |  |
| examples/charm++/load_balancing/hello | ok (6) | pass (2) | pass (3) |  |
| examples/charm++/load_balancing/stencil3d | ok (7) | pass (50) | pass (24) |  |
| examples/charm++/load_balancing/kNeighbor | ok (6) | pass (2) | pass (9) |  |
| examples/charm++/manyToMany | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/matmul | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/matmul-coro | ok (7) | pass (1) | pass (4) |  |
| examples/charm++/namespace | ok (12) | pass (1) | pass (0) |  |
| examples/charm++/piArray | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/PUP/STLPUP | ok (6) | pass (0) | pass (2) |  |
| examples/charm++/PUP/HeapPUP | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/PUP/seekBlock | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/PUP/pupDisk | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/PUP | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/NQueen | ok (15) | pass (11) | pass (4) |  |
| examples/charm++/reductions/simple_reduction | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/reductions/typed_reduction | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/reductions/allReduce | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/ring | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/rings | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/speeds | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/sync_square | ok (6) | pass (0) | pass (0) |  |
| examples/charm++/threaded_ring | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/TRAM/aggregateRandomAccessArray | ok (6) | pass (0) | pass (2) |  |
| examples/charm++/TRAM/aggregateRandomAccessGroup | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_get | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_put | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/get_put_pingpong | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_get | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_put | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/get_put_pingpong | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_get | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_put | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/get_put_pingpong | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/misc/zcpy_immediate | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/simpleZeroCopy | ok (6) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/stencil3d | ok (6) | pass (13) | pass (10) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/simpleZeroCopy | ok (6) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/stencil3d | ok (6) | pass (13) | pass (10) |  |
| examples/charm++/zerocopy/entry_method_api/reg/simpleZeroCopy | ok (6) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/reg/stencil3d | ok (6) | pass (13) | pass (8) |  |
| examples/charm++/zerocopy/entry_method_api/misc/simpleVec | ok (7) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/unreg/simpleBcast | ok (6) | pass (3) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/prereg/simpleBcast | ok (6) | pass (4) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/reg/simpleBcast | ok (6) | pass (4) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/unreg/simpleZeroCopy | ok (6) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/simpleZeroCopy | ok (6) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/nodegroupTest | ok (6) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/simpleZeroCopy | ok (6) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/nodegroupTest | ok (6) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/multiplePostedBuffers | ok (6) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/large_readonly | ok (5) | pass (2) | pass (3) |  |

Counts: build ok: 82, run1p pass: 82, run2p pass: 82

Directories with a test target that no aggregator Makefile reaches (not run in tier ex): examples/ParFUM, examples/ParFUM/2Dexample, examples/ParFUM/TOPS_simple2D, examples/ParFUM/billion2D, examples/ParFUM/globalExample, examples/ParFUM/simple2D, examples/charm++/AMPI-interop, examples/charm++/PICS/ping, examples/charm++/TRAM/randomAccessArray, examples/charm++/TRAM/randomAccessGroup, examples/charm++/arraysection, examples/charm++/ckloop/simpleLoopBench, examples/charm++/cuda, examples/charm++/cuda/busywait, examples/charm++/cuda/gpudirect, examples/charm++/cuda/gpudirect/chantest, examples/charm++/cuda/gpudirect/jacobi2d, examples/charm++/cuda/gpudirect/jacobi2d-imbalance, examples/charm++/cuda/gpudirect/jacobi3d, examples/charm++/cuda/gpudirect/sdag, examples/charm++/cuda/gpudirect/verify, examples/charm++/cuda/hello, examples/charm++/cuda/matmul, examples/charm++/cuda/mempool, examples/charm++/cuda/qdtest, examples/charm++/cuda/resume_thread, examples/charm++/cuda/stencil2d, examples/charm++/cuda/vecadd, examples/charm++/f90charm, examples/charm++/f90charm/hello, examples/charm++/f90charm/hello2D, examples/charm++/f90charm/ldbDemo, examples/charm++/f90charm/ldbRedDemo, examples/charm++/f90charm/sdag-case, examples/charm++/future, examples/charm++/hello/1darraymsg, examples/charm++/hello/3dmultiarrays, examples/charm++/hello/dllarray, examples/charm++/lvServer, examples/charm++/mpi-charmcollide, examples/charm++/mpi-coexist, examples/charm++/openmp/simpleLoopBench, examples/charm++/shared_runtimes/kokkos/hello, examples/charm++/shared_runtimes/kokkos/vecadd, examples/charm++/shared_runtimes/openmp-offload/vecadd, examples/charm++/shared_runtimes/raja/hello, examples/charm++/shared_runtimes/raja/vecadd, examples/charm++/whenidle, examples/multiphaseSharedArrays, examples/multiphaseSharedArrays/matmul

## Excluded directories (coverage/exclude.txt)

```
tests/ampi              # needs ./build AMPI: the charm++ target builds no ampicxx
examples/ampi           # needs ./build AMPI: no ampicxx
examples/collide        # needs ./build LIBS (collidecharm.h, libmodulecollidecharm) and AMPI (collidethread)
tests/charm++/longIdle  # does not build: reconverse has no CcdCallOnConditionOnPE (RECONVERSE_NA in tests/charm++/Makefile)
tests/charm++/io_read   # SIGSEGV with 1 and with 2 processes
examples/charm++/zerocopy/entry_method_post_api/unreg/nodegroupTest  # its test always runs 2 processes; unregistered zerocopy across processes aborts with "Network completion failed for peer rank 0"
```

## Notes

- ci: llvm-cov warned that 24627 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all: llvm-cov warned that 25304 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all+ex: llvm-cov warned that 27072 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- Denominators move between configurations (header instantiations, build options, which binaries were built), so compare percentages loosely and covered-line counts of one file where it matters.
- Files: report/<label>.profdata, report/<label>-report.txt (llvm-cov report, unmapped paths), report/<label>-summary.json, report/<label>.lcov, report/objects.txt, results-<tier>.tsv, vacuous-<tier>.tsv, logs/<tier>/.
