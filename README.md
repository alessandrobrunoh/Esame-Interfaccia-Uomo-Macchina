# Relazione Tecnica – Integrazione TwinCAT HMI e Grafana

## Obiettivo del progetto

L’obiettivo del progetto è stato realizzare un’interfaccia HMI (Human Machine Interface) basata su TwinCAT HMI integrando dashboard Grafana per la visualizzazione dei dati di processo e rendendo l’applicazione accessibile da dispositivi remoti tramite protocollo HTTPS.

---

## Ambiente di sviluppo

### Software utilizzato

- TwinCAT 3 XAE (eXtended Automation Engineering)
- TwinCAT HMI Engineering 1.12.762.57
- TwinCAT HMI Server 1.12.762.57
- Grafana
- Oracle VirtualBox
- Windows 10 (Virtual Machine)

---

## Architettura del sistema

Il sistema è stato realizzato all’interno di una macchina virtuale Windows 10 eseguita tramite Oracle VirtualBox.

L’applicazione HMI è composta da:

- TwinCAT HMI Server
- Dashboard Grafana integrate nell’interfaccia HMI
- Accesso remoto tramite browser web

---

## Configurazione HTTPS

Per consentire l’accesso remoto in modo sicuro è stato configurato il protocollo HTTPS.

### Endpoint configurati

| Protocollo | Porta |
|------------|--------|
| HTTP | 2010 |
| HTTPS | 2020 |

### Certificati

È stato utilizzato il sistema di certificati integrato di TwinCAT HMI.

Nella sezione:

```text
TcHmiSrv
└── Security
```

sono stati configurati:

- Certificato server
- Chiave privata
- Certificato Root Self-Signed

necessari per l’esposizione dell’applicazione tramite HTTPS.

Il browser segnala inizialmente il certificato come non attendibile poiché autofirmato (*self-signed*), comportamento previsto in ambiente di sviluppo.

### Esempio comandi per creazione certificato SSL self-signed

Creazione del certificato tramite PowerShell:

```powershell
New-SelfSignedCertificate `
  -DnsName "192.168.1.23" `
  -CertStoreLocation "cert:\LocalMachine\My" `
  -FriendlyName "TwinCAT HMI HTTPS" `
  -NotAfter (Get-Date).AddYears(5)
```

Esportazione del certificato in formato `.cer`:

```powershell
$cert = Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.FriendlyName -eq "TwinCAT HMI HTTPS" }
Export-Certificate -Cert $cert -FilePath "C:\Certificati\TwinCATHMI.cer"
```

Esportazione del certificato con chiave privata in formato `.pfx`:

```powershell
$pwd = ConvertTo-SecureString -String "Password123!" -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath "C:\Certificati\TwinCATHMI.pfx" -Password $pwd
```

> Nota: questi comandi rappresentano un esempio pratico in ambiente Windows. Nel progetto è stato comunque utilizzato il sistema integrato di certificati di TwinCAT HMI.

---

## Accesso remoto

La macchina virtuale inizialmente utilizzava una configurazione di rete:

```text
NAT
```

che impediva l’accesso da dispositivi esterni.

### Soluzione

La scheda di rete VirtualBox è stata riconfigurata in modalità:

```text
Bridged Adapter
```

ottenendo un indirizzo IP appartenente alla rete locale:

```text
192.168.1.23
```

Questo ha permesso l’accesso remoto tramite:

```text
https://192.168.1.23:2020
```

---

## Gestione CORS e Allowed Origins

Dopo l’attivazione dell’accesso remoto compariva l’errore:

```text
400 Bad Request
Disallowed Origin
```

### Causa

TwinCAT HMI blocca per motivi di sicurezza le richieste provenienti da origini non autorizzate.

### Soluzione

Nella configurazione:

```text
TcHmiSrv
└── Security
    └── Allowed Origins
```

sono state aggiunte le origini autorizzate per consentire l’accesso da host remoti.

---

## Integrazione Grafana

### Problema iniziale

Grafana era configurato per essere raggiunto tramite:

```text
http://localhost:3000
```

Questa configurazione funzionava solo all’interno della macchina virtuale.

Da remoto il browser tentava infatti di raggiungere:

```text
localhost
```

sul computer client e non sulla macchina virtuale.

---

## Abilitazione dell'Embedding Grafana

Per consentire l’inclusione delle dashboard Grafana all’interno di TwinCAT HMI tramite `iframe` è stato necessario creare un nuovo file nella cartella di configurazione di Grafana:

```text
custom.ini
```

abilitando la seguente impostazione:

```ini
[security]
allow_embedding = true
```

Se l’integrazione non funziona ancora, è necessario rimuovere anche l’header HTTP:

```text
X-Frame-Options: deny
```

che impedirebbe il caricamento di Grafana all’interno di pagine esterne.

---

## Firewall

Per consentire l’accesso remoto sono state aperte le seguenti porte nel firewall di Windows:

- 2010
- 2020
- 3000

### Esempio comandi con `netsh`

```cmd
netsh advfirewall firewall add rule name="TwinCAT HMI HTTP" dir=in action=allow protocol=TCP localport=2010
netsh advfirewall firewall add rule name="TwinCAT HMI HTTPS" dir=in action=allow protocol=TCP localport=2020
netsh advfirewall firewall add rule name="Grafana" dir=in action=allow protocol=TCP localport=3000
```

### Esempio comandi con PowerShell

```powershell
New-NetFirewallRule -DisplayName "TwinCAT HMI HTTP" -Direction Inbound -Protocol TCP -LocalPort 2010 -Action Allow
New-NetFirewallRule -DisplayName "TwinCAT HMI HTTPS" -Direction Inbound -Protocol TCP -LocalPort 2020 -Action Allow
New-NetFirewallRule -DisplayName "Grafana" -Direction Inbound -Protocol TCP -LocalPort 3000 -Action Allow
```

---

## Risultato finale

Al termine della configurazione è stato ottenuto:

- Deploy corretto del progetto TwinCAT HMI.
- Accesso remoto tramite browser.
- Comunicazione HTTPS funzionante.
- Dashboard Grafana integrate nell’HMI.
- Accesso da altri dispositivi della rete locale.
- Gestione delle policy di sicurezza (certificati e Allowed Origins).
- Supporto all’embedding di Grafana all’interno dell’applicazione HMI.

---

## Conclusioni

L’integrazione tra TwinCAT HMI e Grafana ha permesso di realizzare una soluzione di supervisione moderna e accessibile da remoto. Attraverso la configurazione di HTTPS, la gestione delle policy di sicurezza e l’abilitazione dell’embedding delle dashboard Grafana, è stato possibile ottenere un sistema sicuro, flessibile e facilmente consultabile da qualsiasi dispositivo collegato alla rete locale.
