<h1 align="center">Daniel Ligay</h1>

<p align="center"><b>I find the shortest way to Domain Admin, then the cheapest way to close it.</b></p>

<p align="center">IT Engineer moving into cybersecurity · Active Directory · Windows Server · Attack-path analysis</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-0D0D0D?style=flat-square&logo=python&logoColor=EF4444" alt="Python">
  <img src="https://img.shields.io/badge/PowerShell-0D0D0D?style=flat-square&logoColor=EF4444" alt="PowerShell">
  <img src="https://img.shields.io/badge/C%2B%2B-0D0D0D?style=flat-square&logo=cplusplus&logoColor=EF4444" alt="C++">
  <img src="https://img.shields.io/badge/TypeScript-0D0D0D?style=flat-square&logo=typescript&logoColor=EF4444" alt="TypeScript">
  <img src="https://img.shields.io/badge/Linux-0D0D0D?style=flat-square&logo=linux&logoColor=EF4444" alt="Linux">
</p>

---

## ShadowCut-AD

Finds the cheapest Active Directory changes that cut off attack paths to Domain Admins, and generates reviewable PowerShell.

<p align="center">
  <a href="https://github.com/dligay/shadowcut-ad"><img src="demo.gif" width="820" alt="ShadowCut-AD demo: attack paths, the plan and the generated PowerShell"></a>
</p>

- SharpHound ingestion and synthetic AD graphs
- Greedy, ML-ranked and exact MILP strategies, benchmarked against each other
- `remediate.ps1` / `rollback.ps1` with `-WhatIf` by default

[**Explore the project →**](https://github.com/dligay/shadowcut-ad) ![tests](https://github.com/dligay/shadowcut-ad/actions/workflows/tests.yml/badge.svg)

## Now

- Next for ShadowCut-AD: validation on real SharpHound collections in a lab
- Working through red team and TryHackMe labs
