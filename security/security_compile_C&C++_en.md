## MindSpore Secure Compilation Options Implementation Requirements (C&C++)

It is recommended to apply the secure compilation options as described below to improve the security quality of releases.

Table of Contents
+ [Enable Address Space Layout Randomization](#enable-address-space-layout-randomization)
+ [Enable Stack Protection](#enable-stack-protection)
+ [Enable GOT Relocation Read-Only](#enable-got-relocation-read-only)
+ [Enable Non-Executable Stack](#enable-non-executable-stack)
+ [Enable _FORTIFY_SOURCE Hardening Checks](#enable-_fortify_source-hardening-checks)
+ [Enable Symbol Hiding](#enable-symbol-hiding)
+ [Enable the -s Option or Use the strip Tool](#enable-the--s-option-or-use-the-strip-tool)
+ [Prohibit the Use of rpath](#prohibit-the-use-of-rpath)



### Enable Address Space Layout Randomization

[Level]

 Required

[Description]

**Linux user space**

**a. Use the command echo 2 >/proc/sys/kernel/randomize_va_space to enable system randomization configuration**

**Phase:** Runtime system configuration

**Scope:** Heap, stack, memory mapping regions (mmap base address, shared libraries, vdso pages)

**Usage:** echo 2 >/proc/sys/kernel/randomize_va_space

**Explanation:**

ASLR is a security protection technique against buffer overflow attacks. By randomizing the layout of linear regions such as the heap, stack, and shared library mappings, it increases the difficulty for attackers to predict target addresses, prevents attackers from directly locating attack code, and thereby stops overflow attacks. When randomize_va_space is 1, the stack, data segment, and VDSO are randomized; when randomize_va_space is 2, heap addresses are also randomized.

ASLR must be enabled at the highest level, i.e., randomize_va_space = 2.

**b. Enable the PIC option for randomized loading of shared libraries**

**Phase:** Compilation option

**Scope:** Shared libraries

**Usage:** -fPIC (-fpic)

**Explanation:**

The position-independent option moves relocations that would occur in the code segment into the data segment, so that the code segment remains unchanged when the .so file is loaded, allowing all processes to share a single copy of the code segment.

Both -fPIC and -fpic instruct GCC to generate position-independent code; the only difference is that -fPIC produces slightly larger code, while -fpic produces relatively smaller code.

**c. Enable the PIE option for randomized loading of executables**

**Phase:** Compile and link options

**Scope:** Executable programs

**Usage:** -fPIE (-fpie) -pie

**Explanation:**

Executables with PIE can be loaded at randomized addresses like shared libraries. Research has shown that PIE can effectively reduce the success rate of fixed-address attacks and buffer overflow attacks.

(1) Pay attention to whether the corresponding hot-patch version supports the PIE option; do not use this option if the scenario does not support it.

(2) -fPIE is a compilation option, and -pie is a link option.

(3) -fPIE produces slightly larger code, while -fpie produces relatively smaller code.



### Enable Stack Protection

[Level]

 Required

[Description]

**Linux user space**

**Phase:** Compilation option

**Scope:** Relocatable files (.o), shared libraries, executable programs

**Usage:** -fstack-protector-all/-fstack-protector-strong

**Explanation:**
When a buffer overflow vulnerability exists, an attacker can overwrite the return address on the stack to hijack the program control flow. After stack protection is enabled, a canary word is inserted between the buffer and control information. When an attacker overwrites the return address, the canary word is usually overwritten as well. By checking whether the canary word has been modified, an overflow attack can be detected.



### Enable GOT Relocation Read-Only

[Level]

 Required

[Description]

**Linux user space**

**a. Partial relocation read-only option**

**Phase:** Link option

**Scope:** Shared libraries, executable programs

**Usage:** -Wl,-z,relro

**Explanation:**

Dynamically linked ELF binaries use a lookup table called the Global Offset Table (GOT) to dynamically resolve functions located in shared libraries. Attackers can carry out attacks by modifying the function address entries in the GOT through buffer overflow. By adding the RELRO option, the GOT can be protected from malicious rewriting.

**b. Full relocation read-only option**

**Phase:** Link option

**Scope:** Shared libraries, executable programs

**Usage:** -Wl,-z,now,relro

**Explanation:**

After enabling partial relocation read-only protection, enabling immediate binding achieves full relocation read-only protection, i.e., Full RELRO (full GOT protection): -Wl,-z,relro,-z,now

This provides good protection against ret2plt attacks, but cannot prevent attacks such as buffer overflow.



### Enable Non-Executable Stack

[Level]

 Required

[Description]

**Linux user space**

**Phase:** Link option

**Scope:** Shared libraries, executable programs

**Usage:** -Wl,-z,noexecstack

**Explanation:**

1. If there are embedded (nested) functions, functional errors may occur; use -Wtrampolines for detection first.



### Enable _FORTIFY_SOURCE Hardening Checks

[Level]

 Required

[Description]

**Linux user space**

**Phase:** Compilation option

**Scope:** Shared libraries, executable programs

**Usage:** -D_FORTIFY_SOURCE=2 (must be used with -O1 or higher optimization levels)

**Explanation:**

_FORTIFY_SOURCE is a buffer hardening mechanism provided by glibc. Once enabled at compile time, high-risk functions such as memcpy, strcpy, sprintf, and gets are replaced with boundary-checking versions (e.g., __memcpy_chk), which abort at runtime on out-of-bounds writes, effectively mitigating buffer overflow attacks. This option takes effect only with optimization levels of -O1 or above. The MindSpore main build and third-party libraries (protobuf, opencv, grpc, libevent, jpeg_turbo, etc.) uniformly append -D_FORTIFY_SOURCE=2 in Release builds.



### Enable Symbol Hiding

[Level]

 Required

[Description]

**Linux user space**

**Phase:** Compilation option

**Scope:** Shared libraries

**Usage:** -fvisibility=hidden

**Explanation:**

By default, all symbols in a shared library are exported to the dynamic symbol table, allowing attackers to reverse-engineer internal implementations using symbol information. With -fvisibility=hidden enabled, symbols not explicitly marked as visible are no longer exported; only the necessary external interfaces are exposed, which significantly reduces the attack surface, and also reduces binary size and speeds up linking. MindSpore has enabled this option in the builds of third-party libraries such as openssl, libevent, and protobuf.

Note: APIs intended for external export must be explicitly declared with __attribute__((visibility("default"))); otherwise they will be hidden, causing functional failures.



### Enable the -s Option or Use the strip Tool

[Level]

 Required

[Description]

**Linux user space**

**Phase:** Link option

**Scope:** Shared libraries, executable programs

**Usage:** -s or the strip tool

**Explanation:**

Symbols play a crucial role in the linking process. The essence of linking is to "glue" multiple different object files together; symbols can be seen as the glue of linking, and the entire linking process is correctly completed based on symbols. After linking is complete, the symbol table no longer serves any purpose for the execution of the executable file, but instead becomes a tool for attackers to construct attacks. Therefore, deleting the symbol table can defend against hacker attacks. In fact, in addition to attack prevention, deleting the symbol table also reduces file size.

1. For static libraries, relocatable files (.o) must not be stripped; otherwise compilation errors occur. This only applies to ELF executables and shared libraries.

2. The "-s" compilation option or the strip tool can be used to remove the symbol table from shared libraries and executable files.

3. It is recommended to use the strip tool directly before release, with the default strip level, e.g., strip bin.out.



### Prohibit the Use of rpath

[Level]

 Required

[Description]

**Linux user space**

**Phase:** Link option

**Scope:** Shared libraries, executable programs

**Usage:** -Wl,--disable-new-dtags,--rpath,/libpath1:/libpath2;-Wl,--enable-new-dtags,--rpath,/libpath1:/libpath2

**Explanation:**

Mainly used to protect against attacks that replace shared libraries of the same name via LD_LIBRARY_PATH. Adding this option allows specifying a runtime search path for shared libraries.

In the default --disable-new-dtags mode (generating DT_RPATH), the search priority of this path is higher than that of the paths specified by LD_LIBRARY_PATH. When an executable searches for shared libraries at runtime, it first looks in the path specified by --rpath before searching the paths specified by LD_LIBRARY_PATH. Therefore, it can effectively defend against attacks that replace shared libraries of the same name via LD_LIBRARY_PATH=[attackpath].

In the --enable-new-dtags mode (generating DT_RUNPATH), the search priority of this path is lower than that of the paths specified by LD_LIBRARY_PATH, and it cannot defend against attacks that replace shared libraries of the same name via LD_LIBRARY_PATH.

However, this option has many limitations. For example, if the pointed-to path is insecure, ordinary users can replace normal programs with malicious programs in these directories, causing privilege escalation and leading to insecure path vulnerabilities. Therefore, the use of rpath is prohibited.
