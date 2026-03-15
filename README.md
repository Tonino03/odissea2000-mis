# 🌊 Odissea 2000 - Management Information System

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Database-Design](https://img.shields.io/badge/Database-ER%20%26%20Relational-blue?style=for-the-badge)
![UML](https://img.shields.io/badge/Modeling-UML-green?style=for-the-badge)

**Odissea 2000 MIS** è un sistema informativo enterprise progettato per la digitalizzazione e l'ottimizzazione operativa del parco acquatico "Odissea 2000". Il sistema gestisce l'intero ciclo di vita del parco: dalla manutenzione critica delle attrazioni alla gestione real-time delle risorse umane e degli eventi stagionali.

---

## 🎯 Obiettivi del Sistema
Sviluppato per supportare un'affluenza di oltre 150.000 visitatori stagionali, il progetto mira a:
- **Digitalizzare la Manutenzione:** Passaggio dai registri cartacei a un tracking digitale in tempo reale per la sicurezza degli scivoli.
- **Ottimizzare il Personale:** Gestione dinamica di circa 200 dipendenti, inclusi bagnini e addetti agli scivoli.
- **Customer Experience:** Centralizzazione di eventi, guest e offerte food per una comunicazione tempestiva all'utente.

---

## 🚀 Funzionalità Chiave

### 🛠️ Gestione Manutenzione & Sicurezza (Area 1)
- **Checklist Digitali:** Monitoraggio componenti meccanici, elettrici e idraulici con interventi programmati e straordinari.
- **Gestione Magazzino:** Controllo scorte pezzi di ricambio e integrazione prezzari fornitori.
- **Pulizia Vasche:** Sistema di rotazione turni bagnini per la sanificazione giornaliera pre-apertura.

### 📅 Eventi & Guest Intelligence (Area 3)
- **Planning Dinamico:** Gestione del calendario eventi con dettagli su orari, prezzi e guest star.
- **Reporting:** Analisi post-evento su incassi, affluenza e feedback operativi.

### 📢 Comunicazione & Marketing (Area 2)
- **Newsletter Engine:** Notifiche automatiche agli utenti iscritti per nuove attrazioni o variazioni di stato (chiusure temporanee, manutenzioni).

---

## 🛠️ Stack Tecnologico & Architettura

Il sistema adotta un'architettura **Multi-Layer** con una solida base di persistenza relazionale.

| Componente | Tecnologia | Descrizione |
| :--- | :--- | :--- |
| **Frontend** | **Java / JS** | Dashboard amministrativa intuitiva e responsive. |
| **Backend** | **Java** | Core logic per la gestione di transazioni e permessi. |
| **Database** | **MySQL** | Archiviazione affidabile con vincoli di integrità e trigger complessi. |
| **Modeling** | **UML / E-R** | Progettazione concettuale, logica e di business. |

---

## 🧠 Logica Tecnica & Data Integrity

### Vincoli e Trigger Database
Per garantire l'atomicità e la coerenza dei dati, sono stati implementati trigger SQL avanzati:
- **Consistency Check:** Impedisce l'assegnazione simultanea di un tecnico a più manutenzioni nella stessa data/ora.
- **Anti-Overlap:** Evita la sovrapposizione temporale di eventi programmati nella stessa data.

### Gestione Permessi (RBAC)
Il sistema implementa un modello **Role-Based Access Control** gerarchico:
- **Admin:** Controllo totale e gestione permessi.
- **Responsabili:** Accesso alle aree Manutenzione, Eventi o Personale.
- **Operativi:** Visualizzazione limitata alle distinte di lavoro e turni pulizia.

---

## 📸 Mockup & UI Design
Il design dell'interfaccia segue una logica di navigazione cromatica per facilitare l'uso sotto stress operativo:
- **Rosso:** Home Page e sezioni critiche.
- **Arancione:** Form di inserimento e modifica dati.
- **Verde:** Dettagli entità e anagrafiche.

---

## 🔧 Setup & Installazione
1. Clonare la repository.
2. Importare lo schema SQL in **MySQL Workbench**.
3. Configurare il backend Java con le credenziali del database.
4. Avviare l'applicazione e accedere tramite la schermata di login.

---

## 👥 Contributors
Progetto realizzato in collaborazione da:
* **[Samuele Ferraro](https://github.com/samueleferraro)** (matr. 239847)
* **[Antoniopio Giurranna](https://github.com/Tonino03)** (matr. 246294)
* **[Vittorio De Santis](https://github.com/vittoriodesantis)** (matr. 240296)
* **[Matteo Barbaro](https://github.com/matteobarbaro)** (matr. 245914)
