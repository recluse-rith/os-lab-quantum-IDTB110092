# OS Lab: Quantum Widget Exploit & Security
**Student Name:** Ron Sovanrith  
**Student ID:** IDTB110092  
**Date:** March 16, 2026

---

## 1. Level 2: Input Validation & Logic
I implemented logic to prevent negative quantities, non-integer inputs, 
and overdrafts.

### Verification Output:
![Level 2 Results](level2.jpg)
*This screenshot shows successful purchases and the "Error: Invalid Input" 
messages.*

---

## 2. Level 3: TOC-TOU Race Condition
Before patching, the `bot_swarm` script caused a "Time-of-Check to 
Time-of-Use" vulnerability. Because multiple processes read the inventory 
before others updated it, the final count was not zero.

### Experiment Results (5 Runs):
1. Run 1: 88
2. Run 2: 92
3. Run 3: 84
4. Run 4: 90
5. Run 5: 86

### Verification Output:
![Level 3 Race Condition](level3.jpg)
*This screenshot shows the inventory resulting in a number greater than 
0.*

---

## 3. Level 4: The Mutex Patch
I patched the race condition using `flock` to create an exclusive lock on 
`inventory.lock`. This ensures atomic transactions even during heavy 
concurrent access.

### Verification Output (Inventory at 0):
![Level 4 Success](level4.jpg)
*This screenshot proves that with the patch, 50 bots buying 2 widgets each 
results in exactly 0 inventory.*

---

## 4. Level 5: Red Team vs Blue Team (Public API)
I established a Public API in a DMZ folder (`public_api`). By configuring 
directory traversal (`o+x`) and specific file permissions (`o+rw`), I 
allowed my partner (**g11-run-chandara**) to interact with my service 
while maintaining security.

### Red Team Attack Verification:
![Level 5 Results](level5.jpg)
*This screenshot verifies that my partner's bot swarm successfully hit my 
API, as evidenced by the concurrent logs in sales.log.*

---

## 5. Level 6: Secure Drop Zone (Sticky Bit)
I created the `vendor_reports` directory with `777` permissions and 
applied the **Sticky Bit** (`+t`). This ensures that in a shared 
environment, users can create files but cannot delete files owned by 
others.

### Permission Verification:
![Level 6 Sticky Bit](level6.jpg)
*Note the 't' in the permissions string: `drwxrwxrwt`.*

---

## 6. Level 7: Forensic Cleanup Script
I developed a Bash script using a `for` loop and string manipulation to 
automatically sort legacy files into organized directories based on their 
extensions (.log, .csv, .tmp).

### Cleanup Verification:
![Level 7 Cleanup](level7.jpg)
*This screenshot shows the directory structure after running ./cleanup.*
