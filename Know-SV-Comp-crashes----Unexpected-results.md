## Arguably unsound
- [ ] sv-comp/sv-benchmarks/c/loops/linear_search.c : Argument whether reading from memory with indeterminate value is UB.

## Unsound
- [x] goblint-regression/28-race_reach_19-callback_racing.yml (Fixed after update to test a15d799)

## Crashes
### Region offset: Type mismatch #118
- [ ] ldv-linux-3.16-rc1/205_9a_array_unsafes_linux-3.16-rc1.tar.xz-205_9a-drivers--net--arcnet--rfc1201.ko-entry_point.cil.out.i
- [ ] ldv-linux-3.16-rc1/205_9a_array_unsafes_linux-3.16-rc1.tar.xz-205_9a-drivers--net--ethernet--micrel--ks8842.ko-entry_point.cil.out.i
- [ ] ldv-linux-3.16-rc1/205_9a_array_unsafes_linux-3.16-rc1.tar.xz-205_9a-drivers--net--wireless--ath--ath6kl--ath6kl_usb.ko-entry_point.cil.out.i
- [ ] ldv-linux-3.16-rc1/205_9a_array_unsafes_linux-3.16-rc1.tar.xz-205_9a-drivers--net--wireless--libertas--usb8xxx.ko-entry_point.cil.out.i
- [ ] ldv-linux-3.16-rc1/205_9a_array_unsafes_linux-3.16-rc1.tar.xz-205_9a-drivers--net--wireless--mwifiex--mwifiex_usb.ko-entry_point.cil.out.i
- [ ] ldv-linux-3.16-rc1/205_9a_array_unsafes_linux-3.16-rc1.tar.xz-205_9a-drivers--net--wireless--rtl818x--rtl8180--rtl818x_pci.ko-entry_point.cil.out.i
- [ ] ldv-linux-4.2-rc1/linux-4.2-rc1.tar.xz-32_7a-drivers--misc--sgi-gru--gru.ko-entry_point.cil.out.i
- [ ] ldv-linux-4.0-rc1-mav/linux-4.0-rc1---drivers--misc--sgi-gru--gru.ko.cil.i
- [ ] ldv-linux-4.0-rc1-mav/linux-4.0-rc1---drivers--usb--gadget--udc--net2272.ko.cil.c

### Verify (Error)
- [ ] seq-mthreaded-reduced/pals_opt-floodmax.3.1.ufo.UNBOUNDED.pals.c.v+cfa-reducer.yml (**could not reproduce locally**)


### Incompatible ikinds
- [X] loops-crafted-1/sumt2.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt3.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt4.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt5.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt6.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt7.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt8.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops-crafted-1/sumt9.yml [5822d3](https://github.com/goblint/analyzer/commit/5822d335d1514d9971464980edeb2854c254b26f)
- [X] loops/veris.c_NetBSD-libc_loop.yml [bfae2d](https://github.com/goblint/analyzer/commit/bfae2dfa0d320b33e3355a175bbb5416a8245560)
- [X] loops/verisec_NetBSD-libc_loop.yml [bfae2d](https://github.com/goblint/analyzer/commit/bfae2dfa0d320b33e3355a175bbb5416a8245560)