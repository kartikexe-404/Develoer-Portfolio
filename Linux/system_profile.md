# MacBook Air M5 – System Profile

**Name:** Kartik Goyal 
**Roll Number:** 2601730460   
**University:** KR Mangalam University  
**Batch:** 2026–2030  

## 1. System Hardware and Software Specifications

The following table contains the hardware and software specifications of my workstation, Apple MacBook Air powered by the M5 chip.

| **Component** | **Specification** |
|---|---|
| Device Model | Apple MacBook Air (M5) |
| Processor | Apple M5 Chip |
| CPU Cores | 10 Cores (4 Super Cores + 6 Efficiency Cores) |
| GPU | Apple Integrated GPU (8-core or 10-core, depending on configuration) |
| Neural Engine | 16-core Neural Engine |
| Total RAM | 16 GB Unified Memory |
| Memory Architecture | Unified Memory Architecture |
| Primary Storage | 512 GB SSD |
| Storage Type | Internal Solid-State Drive (SSD) |
| Operating System | macOS (installed version to be verified) |
| Kernel | XNU Darwin Kernel |
| Architecture | ARM64 (Apple Silicon) |
| Display | Liquid Retina Display |

### Commands Used

The following macOS terminal commands can be used to collect system information:

```bash
# Processor information
sysctl -n machdep.cpu.brand_string

# Number of CPU cores
sysctl -n hw.physicalcpu
sysctl -n hw.logicalcpu

# Memory information
system_profiler SPMemoryDataType

# Storage information
system_profiler SPStorageDataType

# Operating system version
sw_vers

# Kernel and system information
uname -a

# Disk usage
df -h
```

**Note:** Memory usage and available storage can change depending on running applications and files. The commands above provide actual system information.

## 2. Binary Number Representation

### A. Decimal to Binary Conversion (75)

To convert decimal 75 into binary, repeatedly divide the number by 2 and record the remainder.

| **Division** | **Quotient** | **Remainder** |
|---|---|---|
| 75 ÷ 2 | 37 | 1 |
| 37 ÷ 2 | 18 | 1 |
| 18 ÷ 2 | 9 | 0 |
| 9 ÷ 2 | 4 | 1 |
| 4 ÷ 2 | 2 | 0 |
| 2 ÷ 2 | 1 | 0 |
| 1 ÷ 2 | 0 | 1 |

Reading the remainders from bottom to top:

**75 (Decimal) = 1001011 (Binary)**

### B. Binary to Decimal Conversion (110101)

Using the positional weight method:

110101₂

= (1 × 2⁵) + (1 × 2⁴) + (0 × 2³) + (1 × 2²) + (0 × 2¹) + (1 × 2⁰)

= 32 + 16 + 0 + 4 + 0 + 1

= **53 (Decimal)**

### C. Why Computers Use Binary

Computers use binary internally because electronic circuits can reliably represent two states, ON (1) and OFF (0). These two states make binary an efficient and dependable system for processing, storing, and transmitting digital information.

Modern processors, including Apple's M5 chip, use binary-based digital logic to perform calculations and execute instructions.
