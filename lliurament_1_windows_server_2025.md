# Lliurament 1 · Coneixem, auditem i preparem el nostre servidor

* **Projecte:** Naix un sistema: centralitza, protegeix i verifica'l (Windows Server 2025)
* **Tècnic del SAT:** Joan Brotons Vidal · Posició a l'aula: **11** (`192.168.11.0/24`)
* **Empresa:** Seu única a **Alcoi** · Departaments: **Direcció, Administració, Comercial, Producció i SAT**
* **Entorn:** VM `WinServer2025-DC` (`DC-JOAN11` · `192.168.11.10`) i client `W11-CLIENT11` (`192.168.11.20`)

## 1. Comparativa de Windows Server 2025 (Standard vs. Datacenter) i identificació real

### 1.1 Comparativa breu entre edicions

| Característica | Windows Server 2025 Standard | Windows Server 2025 Datacenter |
| :--- | :--- | :--- |
| **Drets de virtualització (OSE / VM)** | Fins a **2 màquines virtuals** Windows Server (més contenidors Hyper-V aïllats) per llicència completa del servidor físic | Màquines virtuals Windows Server **il·limitades** sobre el maquinari llicenciat |
| **Emmagatzematge avançat** | *Storage Replica* limitat (1 volum de fins a 2 TB); sense *Storage Spaces Direct* | ***Storage Spaces Direct (S2D)*** i *Storage Replica* il·limitat |
| **Xarxes definides per programari (SDN)** | No inclòs | Inclòs (*Network Controller*, virtualització completa de xarxa) |
| **Màquines virtuals blindades (*Shielded VMs*)** | No inclòs | Inclòs (xifratge amb HGS / TPM virtual) |
| **Model de llicenciament** | Per nuclis físics del servidor (mínim 16 nuclis) + **CAL** d'usuari o dispositiu | Per nuclis físics del servidor (mínim 16 nuclis) + **CAL** d'usuari o dispositiu |
| **Adequació a l'empresa d'Alcoi** | **Adequada** (pime de seu única amb baixa densitat de servidors virtuals) | Sobredimensionada (orientada a grans centres de dades i núvols privats) |

### 1.2 Identificació real de l'edició, modalitat d'instal·lació i estat de llicència

Auditat en PowerShell amb privilegis d'administrador mitjançant `Get-ComputerInfo`, `DISM /Online /Get-CurrentEdition` i `slmgr /dli`, sense pressuposar ni llicència comercial ni drets de virtualització:

| Paràmetre auditat | Resultat real obtingut | Interpretació tècnica |
| :--- | :--- | :--- |
| **Producte (`WindowsProductName`)** | `Windows Server 2025 Standard Evaluation` | Edició Standard en modalitat d'avaluació |
| **ID d'edició (`DISM` / `EditionId`)** | `ServerStandardEval` | Imatge `10.0.26100.32230` (compilació `10.0.26100`) |
| **Modalitat (`WindowsInstallationType`)** | `Server` (**Desktop Experience**) | Instal·lació amb interfície gràfica completa (GUI); en *Server Core* indicaria `Server Core` |
| **Canal i estat de llicència (`slmgr /dli`)** | Canal `TIMEBASED_EVAL` (clau parcial `7H9YG`) | Avaluació temporal de 180 dies; resten **167 dies** (`239.186 minuts`) d'ús |
| **Llicència i drets de virtualització** | **No pressuposats (avaluació)** | Vàlida per al laboratori de proves, però sense drets comercials de producció ni virtualització (en producció caldria convertir a `ServerStandard` amb `DISM /Online /Set-Edition` i adquirir llicència per nuclis + CAL) |

## 2. Funcions dels serveis de Windows Server 2025

1. **AD DS (*Active Directory Domain Services*):** Servei de directori centralitzat que emmagatzema les identitats i els objectes de la xarxa (usuaris, grups, equips i unitats organitzatives). Gestiona l'autenticació segura mitjançant **Kerberos** i les consultes amb **LDAP**, permetent l'inici de sessió únic (*Single Sign-On*) a tota l'empresa.
2. **DNS (*Domain Name System*):** Tradueix noms de domini a adreces IP i viceversa. En Active Directory és imprescindible perquè allotja els registres de servei (**SRV**, com `_ldap._tcp` i `_kerberos._tcp`) mitjançant els quals els clients localitzen els controladors de domini i el catàleg global.
3. **DHCP (*Dynamic Host Configuration Protocol*):** Assigna de manera automàtica adreces IP, màscara de subxarxa, passarel·la per defecte i servidors DNS als equips client. *(Al laboratori `192.168.11.0/24` es manté desactivat per conservar l'adreçament estàtic assignat; en producció centralitzaria el repartiment d'IPs als equips departamentals).*
4. **GPO (*Group Policy Objects*):** Objectes de directiva de grup que apliquen configuracions de seguretat, restriccions d'escriptori, mapatge automàtic d'unitats de xarxa i desplegament de programari segons la Unitat Organitzativa (OU) de l'usuari o de l'equip.
5. **SMB (*Server Message Block*):** Protocol de compartició de fitxers i impressores en xarxa (versió **SMB 3.1.1** amb xifratge i signatura de paquets), que treballa conjuntament amb els permisos del sistema de fitxers **NTFS** per controlar l'accés per departaments.
6. **Hyper-V:** Hipervisor natiu de tipus 1 integrat en Windows Server per executar màquines virtuals i contenidors aïllats. *(Documentat com a **N/C** per a virtualització imbricada dins de VirtualBox per limitació de recursos de l'equip físic; es proposa comprovar-ne la disponibilitat del rol amb `Get-WindowsFeature Hyper-V` sense arrancar VM imbricades).*
7. **Windows LAPS (*Local Administrator Password Solution*):** Gestiona i rota automàticament la contrasenya de l'administrador local de cada equip unit al domini, emmagatzemant-la xifrada dins d'Active Directory per evitar contrasenyes locals compartides o estàtiques.
8. **Administració remota:** Conjunt de mecanismes per administrar el servidor sense entrar per consola local: **RSAT** (eines remotes des del client Windows 11 del SAT), **Windows Admin Center** (panell web), **PowerShell Remoting (WinRM)** i **Escriptori Remot (RDP)**.
9. **Còpies de seguretat (*Windows Server Backup*):** Eina nativa (`wbadmin`) per fer còpies de volums complets, fitxers i especialment de l'**Estat del Sistema (*System State*)**, que conté la base de dades d'Active Directory (`NTDS.dit`), la carpeta `SYSVOL` i el registre de Windows.
10. **Monitoratge:** Conjunt d'eines integrades (**Visor d'esdeveniments**, **Monitor de rendiment / PerfMon**, **Monitor de recursos** i **Administrador del servidor**) per auditar inicis de sessió, detectar colls de botella (CPU, RAM, disc o xarxa) i supervisar l'estat dels serveis.

## 3. Edicions de Windows 11 compatibles amb AD DS i alternatives per a Home

### 3.1 Compatibilitat per edició de Windows 11

* **Edicions que admeten unió tradicional a un domini AD DS:**
  * **Windows 11 Pro**
  * **Windows 11 Pro for Workstations**
  * **Windows 11 Enterprise**
  * **Windows 11 Education**
  * **Windows 11 IoT Enterprise / LTSC**
* **Edició que NO admet unió tradicional a AD DS:**
  * **Windows 11 Home:** No incorpora el client d'unió a domini tradicional, no genera compte d'equip a Active Directory, no processa directives de grup (GPO) ni permet emmagatzemar claus de recuperació de BitLocker a AD (només permet vincular un compte laboral o educatiu en Microsoft Entra ID a nivell d'aplicacions).

### 3.2 Alternatives d'accés a recursos per a equips que no puguen unir-se

1. **Accés a carpetes compartides SMB amb credencials explícites:** Mapar les unitats departamentals indicant manualment un usuari i contrasenya vàlids del domini (`JOAN11\usuari`) i desar-los al **Gestor de credencials** de Windows:
   ```cmd
   net use Z: \\192.168.11.10\Comercial$ /user:JOAN11\usuari.comercial /persistent:yes
   ```
2. **Escriptori Remot (RDP) o aplicacions publicades (RemoteApp):** Connectar-se (mitjançant VPN si és accés extern) a un equip o servidor de terminals unit al domini per treballar directament dins de l'entorn corporatiu.
3. **Aplicacions i portals web interns (Intranet):** Accedir via navegador (HTTPS) a serveis interns (ERP web, gestió documental, correu o repositoris) que autentiquen contra Active Directory mitjançant LDAP/LDAPS sense requerir que el sistema operatiu client siga membre del domini.
4. **Actualització d'edició (*In-place Upgrade*) a Windows 11 Pro:** Si l'equip és corporatiu i s'ha d'integrar plenament, introduir una clau de llicència **Windows 11 Pro** (des de *Configuració → Sistema → Activació* o amb `changepk.exe`) per habilitar la unió al domini sense reinstal·lar.

## 4. Integració de Debian / GNU/Linux i macOS en una xarxa Active Directory

### 4.1 Eines i serveis compatibles

* **Debian / altres GNU/Linux:**
  * **`realmd` + `SSSD` (*System Security Services Daemon*) + `adcli` + `krb5-user`:** És l'estàndard modern. `realmd` descobreix el domini mitjançant DNS/LDAP, `adcli` registra el compte d'equip a AD i `SSSD` gestiona l'autenticació Kerberos/LDAP i la memòria cau de credencials fora de línia.
  * **`Samba` + `Winbind`:** Alternativa clàssica útil quan el servidor Linux actua també com a servidor d'arxius SMB integrat al domini i necessita traducció avançada de SID de Windows a UID/GID de Linux.
* **macOS:**
  * **Utilitat de Directoris (*Directory Utility* / ordre `dsconfigad`):** Client nadiu d'Apple que enllaça el Mac al domini AD mitjançant LDAP i Kerberos.
  * **Extensió Kerberos SSO (Apple):** Permet obtindre i renovar tiquets Kerberos des de la barra de menús sense vincular completament el dispositiu si s'administra via MDM.

### 4.2 Diferències segons l'àmbit d'integració

| Àmbit d'integració | Debian / GNU/Linux | macOS |
| :--- | :--- | :--- |
| **Inici de sessió (Identitat)** | Mitjançant **PAM + NSS + SSSD** (o Winbind). L'usuari inicia sessió amb `usuari@joan11.local` o `JOAN11\usuari` i el mòdul `pam_mkhomedir` crea el seu `/home` automàticament | Mitjançant el connector AD d'**Utilitat de Directoris** (comptes mòbils sincronitzats amb Kerberos) o Kerberos SSO vinculat a un compte local |
| **Accés a recursos SMB** | Amb el paquet `cifs-utils` (`mount -t cifs -o sec=krb5`) o des del gestor de fitxers reutilitzant el tiquet Kerberos de la sessió o credencials explícites (`domain=JOAN11`) | Suport nadiu des del **Finder** (`Cmd + K` → `smb://DC-JOAN11/recurs`). Si l'usuari té tiquet Kerberos actiu, l'autenticació és transparent (*SSO*) |
| **Administració per GPO** | **No aplica GPO natives de Windows.** `SSSD` només admet regles bàsiques de control d'accés (`ad_gpo_access_control`). La gestió centralitzada es fa amb **Ansible**, **Puppet** o **ADsys** | **No aplica GPO natives de Windows.** L'administració centralitzada es realitza mitjançant una plataforma **MDM** (*Mobile Device Management* com Jamf, Intune o Mosyle) amb perfils `.mobileconfig` |

## 5. Disseny del domini, nom DNS, OU, grups, equips, rols de cada VM i recursos

Es conserva l'adreçament **`192.168.11.0/24`** i els identificadors assignats al laboratori:

* **Nom DNS del domini:** `joan11.local`
* **Nom NetBIOS:** `JOAN11`
* **Nivell funcional del bosc i del domini:** Windows Server 2025 (o Windows Server 2016+ per compatibilitat)

### 5.1 Jerarquia d'Unitats Organitzatives (OU)

```text
joan11.local
└── OU=Alcoi
    ├── OU=Usuaris
    │   ├── OU=Direccio
    │   ├── OU=Administracio
    │   ├── OU=Comercial
    │   ├── OU=Produccio
    │   └── OU=SAT
    ├── OU=Equips
    │   ├── OU=Direccio
    │   ├── OU=Administracio
    │   ├── OU=Comercial
    │   ├── OU=Produccio
    │   └── OU=SAT
    ├── OU=Grups
    └── OU=Servidors
```

### 5.2 Disseny de grups de seguretat (Estratègia AGDLP)

* **Grups Globals de departament (`OU=Grups`):** Agrupen els comptes d'usuari de cada àrea:
  * `GG_Direccio`
  * `GG_Administracio`
  * `GG_Comercial`
  * `GG_Produccio`
  * `GG_SAT` (amb delegació de suport tècnic sobre `OU=Usuaris` i `OU=Equips`)
* **Grups Locals de Domini per recurs (`OU=Grups`):** S'assignen directament a les ACL de les carpetes compartides:
  * `DL_SMB_Direccio_RW`, `DL_SMB_Administracio_RW`, `DL_SMB_Comercial_RW`, `DL_SMB_Produccio_RW`, `DL_SMB_SAT_RW` i `DL_SMB_Comu_RO`.

### 5.3 Equips i rols de cada màquina virtual (Infraestructura Windows Server)

| Nom VM (VirtualBox) | Hostname | Sistema Operatiu | Adreça IP | Rol assignat al domini `joan11.local` |
| :--- | :--- | :--- | :--- | :--- |
| **`WinServer2025-DC`** | `DC-JOAN11` (`DC01`) | Windows Server 2025 Standard (Desktop Experience) | `192.168.11.10/24` | Controlador de domini principal, DNS integrat en AD, GPO, servidor de fitxers SMB i Windows LAPS |
| **`WinServer2025-DC02`** *(Lliurament 3)* | `DC02-JOAN11` (`DC02`) | Windows Server 2025 Standard (Server Core) | `192.168.11.11/24` | Segon controlador de domini replicant AD DS i DNS |
| **`Windows 11 (Cliente)`** | `W11-CLIENT11` | Windows 11 Pro 23H2 | `192.168.11.20/24` | Estació client corporativa i consola d'administració remota (RSAT) per al SAT |

*(Nota: la sortida a Internet de la xarxa `192.168.11.0/24` s'encamina a través de la passarel·la del laboratori `192.168.11.3`).*

### 5.4 Recursos compartits SMB necessaris

| Recurs compartit (`\\DC-JOAN11\...`) | Ruta local | Permisos de recurs compartit | Permisos NTFS |
| :--- | :--- | :--- | :--- |
| **`Direccio$`** | `C:\Dades\Direccio` | `Usuaris autenticats: Control total` | `DL_SMB_Direccio_RW` (Modificar), `Admins. del domini` (Control total) |
| **`Administracio$`** | `C:\Dades\Administracio` | `Usuaris autenticats: Control total` | `DL_SMB_Administracio_RW` (Modificar), `Admins. del domini` (Control total) |
| **`Comercial$`** | `C:\Dades\Comercial` | `Usuaris autenticats: Control total` | `DL_SMB_Comercial_RW` (Modificar), `Admins. del domini` (Control total) |
| **`Produccio$`** | `C:\Dades\Produccio` | `Usuaris autenticats: Control total` | `DL_SMB_Produccio_RW` (Modificar), `Admins. del domini` (Control total) |
| **`SAT$`** | `C:\Dades\SAT` | `Usuaris autenticats: Control total` | `DL_SMB_SAT_RW` (Modificar), `Admins. del domini` (Control total) |
| **`Comu`** | `C:\Dades\Comu` | `Usuaris autenticats: Control total` | Tots els `GG_*` (Lectura i execució), `GG_Administracio` i `GG_SAT` (Modificar) |

## 6. Comprovació de comunicació amb el client Windows 11 i resolució de noms

S'han executat les proves de connectivitat i resolució de noms tant al servidor `DC-JOAN11` (`192.168.11.10`) com al client `W11-CLIENT11` (`192.168.11.20`):

### 6.1 Resultats verificats al servidor `DC-JOAN11` (`192.168.11.10`)

* **Ordres executades:** `hostname`, `Get-NetIPConfiguration` i `Resolve-DnsName deb.debian.org`
* **Resultats reals obtinguts:**
  * **Nom d'equip (`hostname`):** `DC-JOAN11`
  * **Interfície de xarxa:** `Ethernet` (Índex `7`, `Intel(R) PRO/1000 MT Desktop Adapter`)
  * **Perfil de xarxa:** `joan11.local`
  * **Adreça IPv4:** `192.168.11.10` · **Passarel·la IPv4:** `192.168.11.3`
  * **Servidors DNS configurats a la NIC:** `8.8.8.8` i `8.8.4.4`
  * **Resolució DNS externa (`Resolve-DnsName deb.debian.org`):** Resolt correctament a través de `debian.map.fastlydns.net` (`151.101.2.132` i registres AAAA IPv6).

### 6.2 Resultats verificats al client `W11-CLIENT11` (`192.168.11.20`)

* **Ordres executades:** `Get-NetIPConfiguration`, `Test-Connection`, `Test-NetConnection` (ports `445`, `3389` i `53`) i `Resolve-DnsName DC-JOAN11`
* **Resultats reals obtinguts:**
  * **Interfície de xarxa:** `Ethernet` (Índex `8`, `Intel(R) PRO/1000 MT Desktop Adapter`)
  * **Perfil de xarxa:** `joan11.local`
  * **Adreça IPv4:** `192.168.11.20` · **Passarel·la IPv4:** `192.168.11.3`
  * **Servidors DNS configurats a la NIC:** `192.168.11.10` (primari) i `192.168.11.3` (secundari)
  * **Connectivitat ICMP (`Test-Connection 192.168.11.10 -Count 3`):** Èxit al 100 % amb latència `0 ms`
  * **Port SMB (`Test-NetConnection 192.168.11.10 -Port 445`):** `TcpTestSucceeded : True` (obert i accessible)
  * **Port DNS (`Test-NetConnection 192.168.11.10 -Port 53`):** `TcpTestSucceeded : True` (servei DNS responent a `192.168.11.10`)
  * **Port RDP (`Test-NetConnection 192.168.11.10 -Port 3389`):** `TcpTestSucceeded : False` (l'Escriptori Remot està desactivat per defecte al servidor; per administrar-lo via RDP caldrà habilitar-lo expressament)
  * **Resolució de nom (`Resolve-DnsName DC-JOAN11`):** Resol `DC-JOAN11.joan11.local` (`Type: A`, `TTL: 3600`, `IPAddress: 192.168.11.10`)

### 6.3 Conclusions tècniques d'auditoria DNS prèvies al Lliurament 2

1. **Ajust recomanat al servidor (`DC-JOAN11`):** Actualment la targeta de xarxa del servidor té configurats `8.8.8.8` i `8.8.4.4` com a DNS directes. Abans o durant la configuració del rol AD DS/DNS al Lliurament 2, la interfície de `DC-JOAN11` ha d'apuntar a `127.0.0.1` / `192.168.11.10` com a DNS preferit i configurar `8.8.8.8` i `8.8.4.4` com a **reenviadors (*Forwarders*)** dins del servei DNS.
2. **Ajust recomanat al client (`W11-CLIENT11`):** El client ja resol `DC-JOAN11.joan11.local` a través de `192.168.11.10`, però convé eliminar `192.168.11.3` com a DNS secundari i deixar únicament `192.168.11.10` perquè Windows no derive consultes dels registres SRV d'Active Directory (`_ldap._tcp.dc._msdcs.joan11.local`) cap a un DNS extern.

## 7. Punt de retorn abans d'instal·lar AD DS i procediment de recuperació

Abans d'instal·lar o modificar rols, DNS o directives de grup, el punt de retorn es realitzarà mitjançant una **instantània (*snapshot*) de VirtualBox** sobre l'estat base auditat de la màquina virtual `WinServer2025-DC`.

### 7.1 Creació de la instantània (*snapshot*) abans d'instal·lar AD DS

* **Màquina virtual:** `WinServer2025-DC`
* **Nom de la instantània:** `punt-retorn-pre-adds`
* **Descripció:** *Estat base auditat de Windows Server 2025 abans d'instal·lar AD DS i DNS*

**Passos per a crear-la des de VirtualBox (interfície gràfica):**
1. Amb la VM `WinServer2025-DC` en estat estable (o apagada), obrir l'administrador de VirtualBox.
2. Anar al menú **Màquina → Fes una instantània...** (o prémer `Ctrl + Shift + S`).
3. Introduir el nom `punt-retorn-pre-adds` i acceptar per guardar l'estat exacte del disc i de la configuració.

**Ordres equivalents des del terminal de l'equip físic (amfitrió):**

```bash
VBoxManage snapshot "WinServer2025-DC" take "punt-retorn-pre-adds" --description "Estat base auditat de Windows Server 2025 abans d'instal·lar AD DS i DNS"
VBoxManage snapshot "WinServer2025-DC" list
```

### 7.2 Procediment de recuperació de l'accés d'administració

En cas que falle la promoció a controlador de domini, es produïsca un error greu al DNS o es perda l'accés d'administració, el servidor es recupera restaurant la instantània creada:

1. **Des de la interfície gràfica de VirtualBox:**
   * Apagar la màquina virtual `WinServer2025-DC`.
   * Accedir a la vista d'**Instantànies** de la VM, seleccionar `punt-retorn-pre-adds`, prémer **Restaura** (desmarcant la creació d'una instantània de l'estat actual defectuós) i tornar a iniciar la màquina virtual.
2. **Des del terminal de l'equip físic (`VBoxManage`):**

```bash
VBoxManage controlvm "WinServer2025-DC" poweroff
VBoxManage snapshot "WinServer2025-DC" restore "punt-retorn-pre-adds"
VBoxManage startvm "WinServer2025-DC"
```

Aquesta operació retorna el disc virtual i la configuració de xarxa exactament a l'estat base auditat en menys d'1 minut, recuperant de manera immediata l'accés local amb el compte `administrador11`.

## Ampliació (`Apte+`): Administració gràfica vs. Server Core i càlcul de recursos

### Comparativa: Desktop Experience (GUI) vs. Server Core

| Criteri | Desktop Experience (GUI) | Server Core (Sense GUI) |
| :--- | :--- | :--- |
| **Interfície i gestió** | Escriptori complet amb Administrador del servidor i consoles MMC locals | Sense escriptori; consola local (`sconfig`, PowerShell) i administració remota via RSAT / Windows Admin Center |
| **Consum de RAM en repòs** | ~2,2 – 3,0 GB | ~0,8 – 1,2 GB (estalvi aproximat d'$1,5\text{ GB}$ per servidor) |
| **Espai en disc base** | ~16 – 20 GB | ~8 – 10 GB |
| **Superfície d'atac i pedaços** | Major (inclou subsistema gràfic i aplicacions d'usuari; més actualitzacions i reinicis) | Molt reduïda (menys serveis actius, menor exposició i menys reinicis mensuals) |
| **Aplicació al projecte** | **`WinServer2025-DC` (`DC01`)**: facilita l'auditoria visual d'OU, DNS i GPO | **`WinServer2025-DC02` (Lliurament 3)**: redueix el consum de RAM i disc en replicar el domini |

### Càlcul aproximat de recursos de l'entorn Windows Server

Calculat sobre l'equip físic del laboratori (**14 nuclis / 18 fils**, $32\text{ GB}$ **de RAM DDR5** i SSD extern per USB 3.0):

| Màquina Virtual | Modalitat | vCPU | RAM assignada | Disc virtual | Fase d'execució |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`WinServer2025-DC` (`DC01` · `.10`)** | Desktop Experience (GUI) | 2 | $3,0\text{ GB}$ | $50\text{ GB}$ | Activa des del Lliurament 1 |
| **`WinServer2025-DC02` (`DC02` · `.11`)** | Server Core (Sense GUI) | 2 | $2,0\text{ GB}$ | $30\text{ GB}$ | Activa a partir del Lliurament 3 |
| **`Windows 11 (Cliente)` (`.20`)** | Desktop (Pro 23H2) | 2 | $4,0\text{ GB}$ | $80\text{ GB}$ | Activa per a proves de domini, GPO i RSAT |
| *Passarel·la de xarxa (`192.168.11.3`)* | *Sense GUI* | *1* | $2,0\text{ GB}$ | $20\text{ GB}$ | *Activa per a sortida DNS/Internet* |
| **Total entorn Windows Server** | — | $7\text{ vCPU}$ | $11,0\text{ GB RAM}$ | $180\text{ GB}$ *(dinàmic)* | **Deixa** $21\text{ GB}$ **de RAM lliures a l'amfitrió** |

## Control d'abast i estat del projecte (Lliurament 1)

| Element | Estat | Detall |
| :--- | :--- | :--- |
| **Auditoria d'edició, modalitat i llicència (`Get-ComputerInfo`, `DISM`, `slmgr`)** | **Executat** | Verificat `Windows Server 2025 Standard Evaluation` (`ServerStandardEval`), modalitat `Desktop Experience`, 167 dies restants |
| **Estudi de serveis, edicions Windows 11 i integració Linux/macOS** | **Executat** | Documentat als apartats 2, 3 i 4 |
| **Disseny d'arquitectura (`joan11.local`, OU, grups AGDLP, recursos SMB)** | **Dissenyat** | Documentat a l'apartat 5 respectant els 5 departaments d'Alcoi i la xarxa `192.168.11.0/24` |
| **Virtualització imbricada amb Hyper-V dins de VirtualBox** | **N/C** | No viable pels recursos d'E/S de l'SSD USB; es proposa validar la disponibilitat del rol amb `Get-WindowsFeature Hyper-V` |
| **Comprovació de xarxa i resolució DNS entre `DC-JOAN11` i `W11-CLIENT11`** | **Executat** | Connectivitat ICMP ($0\text{ ms}$), SMB (`445`), DNS (`53`) i resolució `DC-JOAN11.joan11.local` verificades |
| **Punt de retorn (`snapshot`) i procediment de recuperació** | **Preparat** | Documentat a l'apartat 7 mitjançant instantània de VirtualBox (`punt-retorn-pre-adds`) abans d'instal·lar AD DS |
| **Promoció a DC, creació d'OU/comptes i unió de clients** | **Pendent** | Planificat per al **Lliurament 2** |
| **Desplegament de `DC02` (Server Core), GPO, SMB, LAPS i auditoria final** | **Pendent** | Planificat per als **Lliuraments 3 i 4** |