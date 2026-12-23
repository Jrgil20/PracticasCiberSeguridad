# Prácticas de Ciberseguridad

![Académico](https://img.shields.io/badge/Proyecto-Acad%C3%A9mico-2e7d32?style=flat-square)
![UCAB](https://img.shields.io/badge/UCAB-Ingenier%C3%ADa%20Inform%C3%A1tica-0b2c5f?style=flat-square)
![Asignatura](https://img.shields.io/badge/Asignatura-Ciberseguridad-6f42c1?style=flat-square)
![Informes](https://img.shields.io/badge/Informes-11%20publicados-007ec6?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-MIT-yellow?style=flat-square)

Portafolio académico de las prácticas de laboratorio de la asignatura **Ciberseguridad** (Ingeniería Informática, UCAB). Cada carpeta reúne el informe y las evidencias de una práctica: análisis de vulnerabilidades, análisis de aplicaciones web, ataques de contraseñas, criptografía y técnicas de exploración de sistemas.

## Resumen ejecutivo

**PrácticasCiberSeguridad** reúne 11 informes técnicos de laboratorio que documentan las distintas fases de una evaluación de seguridad ofensiva: reconocimiento y enumeración, análisis de vulnerabilidades en redes y aplicaciones web, explotación, post-explotación y escalada de privilegios, ataques a contraseñas, criptografía aplicada, ingeniería social, segmentación perimetral y sniffing/spoofing.

El trabajo se desarrolló en un laboratorio virtualizado con Kali Linux, Parrot OS, Metasploitable 2, DVWA, PentesterLab y FortiGate VM, empleando herramientas estándar de la industria como Nmap, Nikto, OWASP ZAP, SQLMap, Metasploit, Hydra, SearchSploit, OpenSSL y DNSChef. Cada informe aplica una estructura de consultoría —contexto, objetivos, metodología, comandos explicados, evidencia, análisis de riesgo y recomendaciones de mitigación—, lo que permite reproducir los procedimientos y comunicar los hallazgos con claridad.

**Resultados e impacto:** las prácticas con informe publicado obtuvieron calificaciones entre **14 y 20 puntos sobre 20** (promedio **18,5/20**). El repositorio demuestra competencias técnicas en pentesting web y de red, análisis y explotación de vulnerabilidades, documentación reproducible y aplicación de controles de mitigación en un marco ético y académico.

## Objetivo

El objetivo principal de este repositorio es documentar y compartir el proceso de aprendizaje en diferentes áreas de la ciberseguridad, mostrando ejemplos prácticos, análisis de resultados y reflexiones sobre cada ejercicio realizado.

## Competencias desarrolladas

- Reconocimiento y análisis de vulnerabilidades en sistemas y aplicaciones.
- Uso de herramientas de escaneo y auditoría de seguridad.
- Análisis y explotación de vulnerabilidades web, incluyendo SQL Injection.
- Técnicas de obtención de información y footprinting.
- Ataques y protección de contraseñas.
- Fundamentos de criptografía aplicada.
- Documentación técnica reproducible y comunicación de hallazgos con recomendaciones de mitigación.

## ¿Cómo usar este repositorio?

Puedes navegar por las carpetas de cada práctica para consultar los informes, ejemplos de ataques, resultados de escaneos y análisis realizados. Los archivos están organizados por tipo y temática para facilitar su consulta.

Este repositorio puede servir como referencia para estudiantes, docentes o cualquier persona interesada en aprender sobre ciberseguridad desde un enfoque práctico.

## Prácticas

| Práctica | Título | Nota |
|:---:|---|:---:|
| 2  | Information Gathering II *(sin informe en el repositorio)* | 20\* |
| 3  | [Análisis de Vulnerabilidades](Practica3/practica3.md) | 19 |
| 4  | [Web Application Analysis](Practica4/practica4.md) | 20 |
| 5  | [Web Application Analysis II & SQL Injection](Practica5/Practica5.md) | 20 |
| 6  | [Exploration & Vulnerabilities](Practica6/Practica6.md) | 17 |
| 7  | [Criptografía & Password Attack](Practica7/Practica7.md) | 20 |
| 8  | [Escaneo de Vulnerabilidades y Explotación Avanzada](Practica8/Practica8.md) | [20](Practica8/nota.md) |
| 9  | [Pentesting Integral: Metodología de Red Team Assessment (Reconocimiento, Análisis de Vulnerabilidades, Explotación y Post-Explotación con Nmap, Metasploit, SQLMap, Hydra y Técnicas de Escalada de Privilegios)](Practica9/Practica9.md) | 20 |
| 10 | [Criptografía Simétrica y Asimétrica](Practica10/Practica10.md) | 18 |
| 11 | [Ingeniería Social](Practica11/Practica11.md) | 14 |
| 12 | [Redes y Perímetro (Fortigate)](Practica12/Practica12.md) | 17 |
| 13 | [Sniffing & Spoofing](Practica13/Practica13.md) | 19 |

\* La Práctica 2 no cuenta con un informe enlazable dentro del repositorio. Se conserva la nota registrada originalmente, pero no se incluye en el promedio de las prácticas con informe publicado.

## 🧰 Herramientas por práctica

| Práctica | Herramientas |
|:---:|---|
| 2  | *Sin informe en el repositorio* |
| 3  | ![Nmap](https://img.shields.io/badge/Nmap-Escaneo%20de%20redes-004170?style=flat-square) ![Nikto](https://img.shields.io/badge/Nikto-Esc%C3%A1ner%20web-6f42c1?style=flat-square) |
| 4  | ![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-An%C3%A1lisis%20web-00549e?style=flat-square&logo=owasp&logoColor=white) |
| 5  | ![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-An%C3%A1lisis%20web-00549e?style=flat-square&logo=owasp&logoColor=white) ![Apache2](https://img.shields.io/badge/Apache2-Servidor%20web-d22128?style=flat-square&logo=apache&logoColor=white) ![DVWA](https://img.shields.io/badge/DVWA-Laboratorio%20web-6c757d?style=flat-square) |
| 6  | ![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-An%C3%A1lisis%20web-00549e?style=flat-square&logo=owasp&logoColor=white) ![SQLMap](https://img.shields.io/badge/SQLMap-Inyecci%C3%B3n%20SQL-b60205?style=flat-square) ![Payara](https://img.shields.io/badge/Payara-Servidor%20Java-ff6c2f?style=flat-square) ![Apache2](https://img.shields.io/badge/Apache2-Servidor%20web-d22128?style=flat-square&logo=apache&logoColor=white) ![ModSecurity](https://img.shields.io/badge/ModSecurity-Firewall%20web-1f4e79?style=flat-square) |
| 7  | ![CUPP](https://img.shields.io/badge/CUPP-Diccionarios-8e44ad?style=flat-square) ![Hydra](https://img.shields.io/badge/Hydra-Fuerza%20bruta-dc3545?style=flat-square) ![Ncrack](https://img.shields.io/badge/Ncrack-Auditor%C3%ADa%20de%20red-e67e22?style=flat-square) |
| 8  | ![Nmap](https://img.shields.io/badge/Nmap-Escaneo%20de%20redes-004170?style=flat-square) ![SearchSploit](https://img.shields.io/badge/SearchSploit-Base%20de%20exploits-6a1b9a?style=flat-square) ![Metasploit](https://img.shields.io/badge/Metasploit-Explotaci%C3%B3n-2596be?style=flat-square&logo=metasploit&logoColor=white) |
| 9  | ![Nmap](https://img.shields.io/badge/Nmap-Escaneo%20de%20redes-004170?style=flat-square) ![WhatWeb](https://img.shields.io/badge/WhatWeb-Huella%20web-0d6efd?style=flat-square) ![Dirb](https://img.shields.io/badge/Dirb-Descubrimiento%20web-0f766e?style=flat-square) ![enum4linux](https://img.shields.io/badge/enum4linux-Enumeraci%C3%B3n-495057?style=flat-square) ![SearchSploit](https://img.shields.io/badge/SearchSploit-Base%20de%20exploits-6a1b9a?style=flat-square) ![Nikto](https://img.shields.io/badge/Nikto-Esc%C3%A1ner%20web-6f42c1?style=flat-square) ![SQLMap](https://img.shields.io/badge/SQLMap-Inyecci%C3%B3n%20SQL-b60205?style=flat-square) ![Metasploit](https://img.shields.io/badge/Metasploit-Explotaci%C3%B3n-2596be?style=flat-square&logo=metasploit&logoColor=white) ![Hydra](https://img.shields.io/badge/Hydra-Fuerza%20bruta-dc3545?style=flat-square) ![John the Ripper](https://img.shields.io/badge/John%20the%20Ripper-Cracking%20de%20hashes-343a40?style=flat-square) ![Netcat](https://img.shields.io/badge/Netcat-Reverse%20shell-0b7285?style=flat-square) |
| 10 | ![OpenSSL](https://img.shields.io/badge/OpenSSL-Criptograf%C3%ADa-721412?style=flat-square&logo=openssl&logoColor=white) ![Apache2](https://img.shields.io/badge/Apache2-Servidor%20web-d22128?style=flat-square&logo=apache&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-Automatizaci%C3%B3n-4eaa25?style=flat-square&logo=gnubash&logoColor=white) ![Tar](https://img.shields.io/badge/Tar-Empaquetado-6c757d?style=flat-square) |
| 11 | ![SET](https://img.shields.io/badge/SET-Ingenier%C3%ADa%20social-0f4c5c?style=flat-square) ![cURL](https://img.shields.io/badge/cURL-Pruebas%20HTTP-073551?style=flat-square&logo=curl&logoColor=white) ![Apache2](https://img.shields.io/badge/Apache2-Servidor%20web-d22128?style=flat-square&logo=apache&logoColor=white) ![diff](https://img.shields.io/badge/diff-An%C3%A1lisis%20de%20cambios-6f42c1?style=flat-square) |
| 12 | ![FortiGate](https://img.shields.io/badge/FortiGate-Firewall%20UTM-ee3124?style=flat-square&logo=fortinet&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-Virtualizaci%C3%B3n-183a61?style=flat-square&logo=virtualbox&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-Escaneo%20de%20redes-004170?style=flat-square) ![tcpdump](https://img.shields.io/badge/tcpdump-Captura%20de%20tr%C3%A1fico-495057?style=flat-square) |
| 13 | ![DNSChef](https://img.shields.io/badge/DNSChef-Spoofing%20DNS-5a2d82?style=flat-square) ![host](https://img.shields.io/badge/host-Consultas%20DNS-2b6cb0?style=flat-square) ![ifconfig](https://img.shields.io/badge/ifconfig-Interfaces%20de%20red-4a5568?style=flat-square) ![tee](https://img.shields.io/badge/tee-Registro%20de%20salida-718096?style=flat-square) |

## Estructura del repositorio

- `Practica3/`, `Practica4/`, …, `Practica13/`: carpetas con los informes y archivos de cada práctica.
- Cada carpeta puede contener archivos Markdown, HTML, CSV, TXT y capturas, entre otros, relacionados con la práctica correspondiente.
- `GUIA_ESTANDARES.md`: criterios de calidad y estructura para la redacción de los informes.
- `LICENSE`: licencia MIT del repositorio.

## Información adicional

- **Profesor responsable de la asignatura y generador de las prácticas:**
- Gustavo Adolfo Lara Domínguez
- **Nota:** Las prácticas y ejercicios son diseñados y proporcionados por el profesor. En este repositorio principalmente se incluyen los informes y resultados desarrollados por el estudiante.

## Notas

Las notas reflejan la calificación obtenida en cada informe/práctica.

---

## 📘 Guía de Estándares

Para mantener la calidad y consistencia de los informes en este repositorio, se ha creado una guía basada en las mejores prácticas identificadas (especialmente de la Práctica 8).

Consulta el documento completo aquí: [**Guía de Estándares para Informes de Práctica**](GUIA_ESTANDARES.md)

## 📄 Licencia

Este repositorio se distribuye bajo la licencia [MIT](LICENSE). El material didáctico original de las prácticas es autoría del profesor de la asignatura; los informes y análisis aquí publicados corresponden al trabajo académico del equipo.
