# Инструкции по реагированию на инциденты ИБ (Incident Response Playbooks)

Данный репозиторий содержит структурированные инструкции (плейбуки) по реагированию на критические инциденты информационной безопасности. Каждый документ разработан с учетом методологии NIST SP 800-61 и картирован по матрице тактик и техник MITRE ATT&CK. 

Инструкции адаптированы для совместного использования с SIEM-системой Wazuh (OSSEC) и описывают полный цикл обработки инцидента: от идентификации до пост-инцидентного укрепления систем.

## Архитектура репозитория

```text
├── README.md
└── playbooks/
    ├── IR-PLAYBOOK-001-SSH-RDP-Bruteforce.md
    ├── IR-PLAYBOOK-002-SQL-Injection.md
    ├── IR-PLAYBOOK-003-Phishing-Malware.md
    ├── IR-PLAYBOOK-004-Ransomware-Infection.md
    ├── IR-PLAYBOOK-005-DDoS-HTTP-Flood.md
    ├── IR-PLAYBOOK-006-Local-Privilege-Escalation.md
    ├── IR-PLAYBOOK-007-Insider-Data-Exfiltration.md
    ├── IR-PLAYBOOK-008-Credential-Stuffing.md
    ├── IR-PLAYBOOK-009-API-IDOR-BOLA.md
    └── IR-PLAYBOOK-010-Cryptojacking.md
```

## Матрица покрываемых инцидентов

| Идентификатор | Название инцидента | Критичность | Основная тактика MITRE | Целевой источник логов |
| :--- | :--- | :--- | :--- | :--- |
| **IR-001** | SSH / RDP Brute Force | MEDIUM | Credential Access | Syslog / Security.evtx |
| **IR-002** | SQL Injection | HIGH | Initial Access | Nginx / Apache Access Logs |
| **IR-003** | Phishing & Malware Execution | HIGH | Execution | Windows Sysmon / EDR |
| **IR-004** | Ransomware Infection | CRITICAL | Impact | Wazuh FIM / Auditd |
| **IR-005** | DDoS / HTTP Flood | HIGH | Impact | WAF / Reverse Proxy Logs |
| **IR-006** | Local Privilege Escalation | CRITICAL | Privilege Escalation | Linux Auditd / Events |
| **IR-007** | Malicious Insider Exfiltration | CRITICAL | Exfiltration | Database Audit / Network Logs |
| **IR-008** | Credential Stuffing (ATO) | HIGH | Credential Access | Web API Auth Endpoints |
| **IR-009** | API Unauthorized Access (IDOR) | CRITICAL | Exfiltration | API Gateway Logs |
| **IR-010** | Cryptojacking | HIGH | Impact | CloudTrail / Container Metrics |

## Общая методология реагирования

Каждый плейбук разделен на четыре стандартизированных этапа:

1. **Идентификация и верификация (Identification):** Определение истинности атаки по специфическим техническим маркерам (IoC) и сигнатурам в SIEM.
2. **Сдерживание угрозы (Containment):** Оперативные действия по локализации атаки (сетевая изоляция хостов, аннулирование JWT/сессий, блокировка учетных записей).
3. **Искоренение (Eradication):** Сбор цифровых доказательств (Forensics), фиксация хэш-сумм логов (SHA-256), поиск веб-шеллов и вредоносных артефактов.
4. **Восстановление и укрепление (Recovery & Hardening):** Рекомендации по устранению первопричин (Root Cause), настройка политик наименьших привилегий, квот и кастомных правил корреляции.