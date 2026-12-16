# Huffman-Shannon_fano
# Aim:
Consider a discrete memoryless source with symbols and statistics {0.125, 0.0625, 0.25, 0.0625, 0.125, 0.125, 0.25} for its output. 
Apply the Huffman and Shannon-Fano to this source. 
Show that by drawing the tree diagram, and 
Calculate the average code word length, entropy, variance, redundancy, and efficiency.
# Tools Required:
Google Colab
# Program:
import numpy as np
import math

L = 0
hs = 0
p = []
lk = []

n = int(input("Enter the number of Samples : "))

for i in range(n):
    pr = float(input(f"Enter the probability of sample values {i + 1}: "))
    p.append(pr)

for j in range(n):
    l = float(input(f"Enter the length of the sample values {j + 1}: "))
    lk.append(l)

# Avg length of the code word
for k in range(n):
    Avg1 = p[k] * lk[k]
    L = L + Avg1

# Entropy
for k in range(n):
    e = p[k] * math.log(1 / p[k], 2)
    hs = hs + e

hs = round(hs, 3)

# Efficiency
eff = hs / L
eff = round(eff, 3)

# Redundancy
red = round(1 - eff, 3)

# Variance
var = 0
for k in range(n):
    var1 = p[k] * ((lk[k] - L) ** 2)
    var = var + var1

var = round(var, 3)

print(f"Average Codeword Length is : {L}")
print(f"Entropy is : {hs}")
print(f"Efficiency is : {eff}")
print(f"Redundancy is : {red}")
print(f"Variance is : {var}")
# Calculation:
<img width="892" height="1376" alt="image" src="https://github.com/user-attachments/assets/8c32aeff-9528-40f2-8df5-49a792bfa221" />
<img width="936" height="1514" alt="image" src="https://github.com/user-attachments/assets/8b1e71e5-97e2-4803-870e-afd159875d4a" />
<img width="907" height="1432" alt="image" src="https://github.com/user-attachments/assets/45f4112c-663d-4223-bb7d-199b199fb1d6" />

# Output
<img width="591" height="445" alt="image" src="https://github.com/user-attachments/assets/885d45cc-ce6a-4888-bd42-76054dc09c6a" />

# Results:
Thus, the Source Coding Theorem was successfully simulated and verified using Huffman and Shannon-Fano coding techniques. Huffman coding produced better compression efficiency with a lower average code length compared to Shannon-Fano coding.

