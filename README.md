Computational Theory: Problems

This repository contains my solutions to the Computational Theory problems at ATU Galway. The problems build up to a full implementation of the SHA-256 hash function in Python, following the Secure Hash Standard (FIPS 180-4).

All the work is in problems.ipynb.

Contents
Problem	Topic
1	Representing SHA-256 data: 32-bit words, rotation, padding and the initial hash value
2	The six bitwise functions: Ch, Maj, Σ0, Σ1, σ0 and σ1
3	Generating the 64 round constants K from the cube roots of the first 64 primes
4	Padding a message and parsing it into 512-bit blocks
5	The hash computation: message schedule, rounds and compression
6	The complete sha256 function, tested against Python's hashlib
Setup

You need Python 3 installed.

bash
git clone https://github.com/adamdurand49/ComputationalTheory.git
cd ComputationalTheory
pip install -r requirements.txt
Running the notebook
bash
jupyter notebook problems.ipynb

In Jupyter, choose Kernel → Restart & Run All. Each problem has test cells with assert statements, and the whole notebook runs in a few seconds.

References
National Institute of Standards and Technology (2015). FIPS 180-4: Secure Hash Standard (SHS). https://doi.org/10.6028/NIST.FIPS.180-4
NumPy documentation. https://numpy.org/doc/
Python hashlib documentation. https://docs.python.org/3/library/hashlib.html
