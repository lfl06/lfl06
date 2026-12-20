<p align="center">
  <img src="banner.svg" alt="Mehmet Esad. Computer Engineering." width="100%">
</p>

I'm **Mehmet Esad**, a.k.a. **lfl06**. I study computer engineering. I build backend services with Java and Spring Boot, and I use Python to find out how code really behaves on a CPU.

I like work that can be checked: **documented endpoints, raw data next to the results, and steps anyone can repeat.**

## Start here
<table>
  <tr>
    <td width="50%" valign="top">
      <sub><b>01 / PERFORMANCE</b></sub>
      <h3><a href="https://github.com/lfl06/cpu-thread-scaling-2026">CPU Thread Scaling</a></h3>
      A reproducible study of how PBKDF2 hashing in Python scales from 1 to 16 threads. Includes 675 raw timing measurements, runtime metadata and the analysis scripts.
      <br><br>
      <a href="https://github.com/lfl06/cpu-thread-scaling-2026">Explore the data →</a>
    </td>
    <td width="50%" valign="top">
      <sub><b>02 / BACKEND</b></sub>
      <h3><a href="https://github.com/lfl06/spring-exercise-16">Product REST API</a></h3>
      A CRUD service in Spring Boot with JPA, an H2 database, clear 404 responses and Swagger documentation. Built as coursework, with every endpoint explained.
      <br><br>
      <a href="https://github.com/lfl06/spring-exercise-16">See how it works →</a>
    </td>
  </tr>
</table>

## From the benchmark

**More threads helped in every session up to 8. At 16, the sessions disagreed.**

| Speedup over 1 thread | 2 threads | 4 threads | 8 threads | 16 threads |
|:--|--:|--:|--:|--:|
| Original run | 1.93x | 3.83x | 6.71x | 9.71x |
| Follow-up 1 | 2.06x | 4.23x | 7.52x | 6.62x |
| Follow-up 2 | 2.07x | 4.22x | 7.83x | 7.00x |

<sub>Ratios of median batch times, 100,000 PBKDF2 iterations, new thread pool per batch.</sub>

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Java-14263a?style=flat-square&logo=openjdk&logoColor=f2b134" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-14263a?style=flat-square&logo=springboot&logoColor=f2b134" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Hibernate-14263a?style=flat-square&logo=hibernate&logoColor=f2b134" alt="Hibernate">
  <img src="https://img.shields.io/badge/Thymeleaf-14263a?style=flat-square&logo=thymeleaf&logoColor=f2b134" alt="Thymeleaf">
  <img src="https://img.shields.io/badge/Maven-14263a?style=flat-square&logo=apachemaven&logoColor=f2b134" alt="Maven">
  <img src="https://img.shields.io/badge/Swagger-14263a?style=flat-square&logo=swagger&logoColor=f2b134" alt="Swagger">
  <img src="https://img.shields.io/badge/Python-14263a?style=flat-square&logo=python&logoColor=f2b134" alt="Python">
  <img src="https://img.shields.io/badge/Postman-14263a?style=flat-square&logo=postman&logoColor=f2b134" alt="Postman">
</p>
