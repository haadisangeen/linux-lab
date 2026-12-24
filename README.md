# Linux Shell Lab

Practice notes and scripts for Linux basics, shell scripting, process management and system calls in C.

## Structure

```
linux-shell-lab/
├── shell-basics/
│   ├── commands.md              # core commands, permissions, editors
│   └── demo.sh                  # variables, input, arguments
├── conditionals-loops/
│   ├── examples.sh              # if / if-elif-else / for / while reference
│   ├── demo_conditionals_loops.sh
│   ├── file_check.sh            # file checking utility
│   └── menu.sh                  # case-based menu
├── process-management/
│   └── README.md                # ps, top, kill, nice, fg/bg
└── c-programs/
    ├── process.c                # fork(), exec(), wait()
    └── file_ops.c               # open(), read(), write(), close()
```

## Running the scripts

```bash
chmod +x shell-basics/*.sh conditionals-loops/*.sh
./conditionals-loops/menu.sh
```

## Building the C programs

```bash
sudo apt update
sudo apt install build-essential gdb manpages-dev -y

cd c-programs
gcc process.c -o process && ./process
gcc file_ops.c -o file_ops && ./file_ops && cat sample.txt
```

## Requirements

Ubuntu (native, VM, or WSL) with `bash` and `gcc`.
