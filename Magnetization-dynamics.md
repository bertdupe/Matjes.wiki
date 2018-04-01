# Introduction

# From the Landau Lifschitz (LL) to the Landau Lifschitz Gilbert (LLG) equation

In the classical approximation of the magnetization, the dynamics of magnetic moments is governed by the Landau Lifschitz equation:

*&hbar; dM/dt= (M &times; B) + &alpha; M &times; (M &times; B)*

where *&alpha;* is the damping. The LL equation is easy to code and it is desirable to code things that way.

In order to correct the dynamics for high values of the damping, the LLG equation is used:

*&hbar; dM/dt= (M &times; B) + &alpha; (M &times; dM/dt)*

Usually, the LL equation is extended by the temperature or by the torque and has to be rewritten as LLG.

## How to convert from LL to LLG

To convert the LL to the LLG, we start from the LLG. Each side of the LLG must be multiplied by *M &times;*. This gives:

*&hbar; (M &times; dM/dt)= M &times; (M &times; B) + &alpha; M &times; (M &times; dM/dt)*

This equation can be replaced in the LLG equation

*&hbar; dM/dt= (M &times; B) + &alpha; / &hbar; (M &times; (M &times; B) + &alpha; M &times; (M &times; dM/dt))*

Ce qui conduit à

*(&hbar;^2 + &alpha;^2) dM/dt= &hbar; (M &times; B) + &alpha; (M &times; (M &times; B)