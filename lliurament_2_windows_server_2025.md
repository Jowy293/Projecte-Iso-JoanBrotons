# Lliurament 2 · Construïm el domini i l'autenticació corporativa

* **Projecte:** Naix un sistema: centralitza, protegeix i verifica'l (Windows Server 2025)
* **Tècnic del SAT:** Joan Brotons Vidal · Posició a l'aula: **11** (`192.168.11.0/24`)
* **Empresa:** Seu única a **Alcoi** · Departaments: **Direcció, Administració, Comercial, Producció i SAT**
* **Entorn:** `WinServer2025-DC` (`DC-JOAN11` · `192.168.11.10`) i clients Windows 11 (`W11-CLIENT11` · `192.168.11.20` i `W11-CLIENT11B` · `192.168.11.21`)

---

## Punt de retorn previ i procediment de recuperació

Abans d'instal·lar els rols d'AD DS i DNS o d'aplicar directives de seguretat, s'ha verificat el punt de retorn creat a VirtualBox mitjançant la instantània (*snapshot*) **`punt-retorn-pre-adds`** sobre la màquina virtual `WinServer2025-DC`.

* **Per què s'ha fet:** La promoció a controlador de domini transforma la base de dades local de comptes (SAM) en la base de dades d'Active Directory (`NTDS.dit`) i altera la resolució DNS del servidor. Disposar d'una instantània neta garanteix poder revertir qualsevol fallada de configuració en menys d'1 minut.
* **Procediment de recuperació:**
  1. **Abans o durant la promoció:** Aturar `WinServer2025-DC`, restaurar la instantània `punt-retorn-pre-adds` a VirtualBox i arrancar de nou amb accés local mitjançant `administrador11`.
  2. **Un cop promocionat AD DS:** Arrencar el servidor prement **F8** per accedir al **Mode de Restauració de Serveis de Directori (DSRM)** utilitzant el compte `.\Administrador` i la contrasenya DSRM establerta durant la instal·lació.

---

## 1. Conceptes fonamentals d'Active Directory

* **Domini (*Domain*):** Agrupació lògica d'objectes de xarxa (usuaris, grups, equips i recursos) que comparteixen una mateixa base de dades de directori (`NTDS.dit`), un espai de noms DNS comú (`joan11.local`) i les mateixes polítiques de seguretat. Constitueix una unitat d'administració i replicació.
* **Bosc (*Forest*):** Contenidor de nivell més alt en la jerarquia d'Active Directory. Agrupa un o diversos arbres de dominis que comparteixen un mateix **esquema** (definició dels tipus d'objectes i atributs), un **catàleg global** i relacions de confiança bidireccionals i transitives automàtiques. És el límit real de seguretat d'Active Directory.
* **Controlador de domini (*Domain Controller — DC*):** Servidor amb Windows Server que té instal·lat el rol AD DS, allotja una còpia de lectura/escriptura de la base de dades del directori, processa les sol·licituds d'autenticació (KDC/Kerberos), valida els inicis de sessió i aplica les directives de grup (GPO).
* **Unitat Organitzativa (*Organizational Unit — OU*):** Contenidor dins d'un domini utilitzat per a organitzar jeràrquicament usuaris, grups, equips i altres OU (en el nostre cas, per seu a Alcoi, per tipus d'objecte i pels 5 departaments). Les OU són la unitat mínima a la qual es poden vincular **GPO** i delegar permisos administratius concrets.
* **Grup de seguretat (*Security Group*):** Objecte del directori que agrupa comptes d'usuari, equips o altres grups per a assignar permisos d'accés sobre recursos compartits (NTFS/SMB), drets d'usuari o filtratge de GPO de manera centralitzada, evitant assignar permisos individuals compte per compte.
* **Compte d'equip (*Computer Account*):** Identitat única registrada a Active Directory per a cada ordinador o servidor unit al domini (identificada pel seu nom i un SID propi). Disposa d'una contrasenya interna que el sistema renova automàticament cada 30 dies, permetent autenticar la màquina abans que cap usuari inicie sessió i aplicar-li GPO d'equip.

---

## 2. Paper de DNS, Kerberos, LDAP i NTLM en Active Directory

### 2.1 Funcions de cada servei i protocol

* **DNS (*Domain Name System*):** És el localitzador de serveis d'Active Directory. A més de resoldre noms de màquina a IP (`A` / `AAAA`) i viceversa (`PTR`), emmagatzema els **registres SRV** (com `_ldap._tcp.dc._msdcs.joan11.local` i `_kerberos._tcp.dc._msdcs.joan11.local`) que indiquen als clients quin servidor actua com a controlador de domini i KDC. Sense DNS operatiu, Active Directory no funciona.
* **Kerberos (KDC i tiquets):** Protocol d'autenticació de xarxa basat en criptografia simètrica i segells de temps (requereix sincronització horària inferior a 5 minuts). El controlador de domini executa el **KDC (*Key Distribution Center*)**, que verifica la identitat de l'usuari sense enviar la contrasenya per la xarxa i emet dos tipus de tiquets:
  * **TGT (*Ticket Granting Ticket*):** Tiquet inicial obtingut en iniciar sessió (`krbtgt/JOAN11.LOCAL`), que acredita que l'usuari s'ha autenticat correctament i li permet demanar accés a altres serveis sense tornar a escriure la clau (*Single Sign-On*).
  * **TGS (*Ticket Granting Service*):** Tiquet específic emès a partir del TGT per a accedir a un servei concret del domini (per exemple `LDAP/DC-JOAN11.joan11.local` o carpetes compartides `cifs/`).
* **LDAP (*Lightweight Directory Access Protocol*):** Protocol estàndard d'aplicació (ports `TCP 389` en clar/STARTTLS i `TCP 636` sobre SSL/TLS) utilitzat per a consultar, cercar, afegir i modificar objectes i atributs dins de la base de dades jeràrquica d'Active Directory (per exemple, consultar a quins grups pertany un usuari o quines GPO té assignades).
* **NTLM (*NT LAN Manager*):** Protocol d'autenticació heretat de Windows basat en un mecanisme de desafiament/resposta (*challenge-response*). Es manté per compatibilitat amb aplicacions antigues o connexions per adreça IP directa (quan no es pot resoldre el nom SPN per Kerberos), però és menys segur i no ofereix autenticació mútua ni delegació com Kerberos.

### 2.2 Diferència entre protocol de directori i tecnologia d'autenticació

| Aspecte | Protocol de directori (**LDAP**) | Tecnologia d'autenticació (**Kerberos / NTLM**) |
| :--- | :--- | :--- |
| **Funció principal** | **Accedir i consultar** la informació estructurada emmagatzemada al directori (usuaris, grups, OU, atributs). | **Verificar la identitat** d'un usuari o equip abans de permetre-li iniciar sessió o accedir a un servei. |
| **Què intercanvia** | Consultes de cerca, filtres (`(sAMAccountName=a.gisbert)`), lectura i escriptura d'atributs. | Credencials xifrades, reptes criptogràfics i tiquets temporals (**TGT** / **TGS**). |
| **Relació entre ells** | Una connexió LDAP necessita autenticar-se prèviament (habitualment mitjançant Kerberos via SASL/GSSAPI) per saber quins objectes pot llegir o modificar. | Kerberos consulta el directori intern del DC per comprovar les claus i els grups de l'usuari abans d'emetre el TGT. |

---

## 3. Anàlisi de polítiques de contrasenyes i bloqueig de comptes

### 3.1 Funció i limitacions

* **Política de contrasenyes:** Estableix regles sobre longitud mínima, complexitat, historial de contrasenyes recordades i vigència màxima/mínima.
  * *Limitacions:* En Active Directory tradicional només es pot definir **una única política de contrasenyes per domini** a través de la `Default Domain Policy` (per a aplicar regles diferents a grups específics cal recórrer a *Fine-Grained Password Policies — PSO*). A més, exigir canvis massa freqüents provoca que els usuaris creen patrons previsibles (ex. `Gener2026!`, `Febrer2026!`) o les apunten en paper, i el filtre de complexitat per defecte no comprova si la clau apareix en diccionaris de contrasenyes filtrades.
* **Política de bloqueig de comptes:** Bloqueja temporalment o indefinidament un compte després d'un nombre determinat d'intents fallits d'inici de sessió per frenar atacs de força bruta o *password spraying*.
  * *Limitacions:* Pot provocar **denegació de servei (DoS)** si un atacant (o un servei mal configurat amb credencials caducades en segon pla) força intents fallits sobre comptes legítims. També pot deixar fora l'administració si s'aplica un bloqueig permanent (`durada = 0`) sobre comptes administratius nominatius.

### 3.2 Mesures complementàries recomanades

1. **Autenticació multifactor (MFA / Windows Hello for Business):** Afig un segon factor (PIN biomètric, token TOTP o clau FIDO2) perquè el robatori d'una contrasenya no baste per entrar.
2. **Principi de mínim privilegi i separació de comptes:** Utilitzar comptes estàndard per al treball diari i reservar els comptes amb privilegis d'administració únicament per a tasques de gestió.
3. **Gestió d'administradors locals amb Windows LAPS:** Evita contrasenyes locals compartides entre equips rotant-les automàticament.
4. **Polítiques de contrasenyes detallades (PSO) i auditoria d'esdeveniments:** Aplicar polítiques més estrictes als comptes privilegiats i monitorar els esdeveniments de seguretat (com l'ID `4625` d'error d'inici de sessió i `4740` de bloqueig de compte).

---

## 4. Verificació inicial, instal·lació d'AD DS i DNS i promoció de `DC-JOAN11`

### 4.1 Verificació prèvia del servidor (`DC-JOAN11`)

Abans d'instal·lar els rols, s'ha verificat la configuració base del servidor (`Get-NetIPConfiguration`, `hostname` i sincronització horària `w32tm /query /status`):

* **Nom d'equip:** `DC-JOAN11` (coherent amb l'esquema de noms del laboratori).
* **Adreça IPv4 i màscara:** `192.168.11.10/24` (IP estàtica indispensable perquè els clients localitzen sempre el DC a la mateixa adreça).
* **Passarel·la per defecte:** `192.168.11.3`.
* **Hora i zona horària:** Sincronitzada i alineada amb els clients (`UTC+01:00 Madrid`), requisit crític perquè **Kerberos** rebutja l'autenticació si el desfasament horari supera els **5 minuts**.

### 4.2 Instal·lació d'AD DS + DNS i promoció a primer controlador de domini

S'han instal·lat els rols **Serveis de domini d'Active Directory (AD DS)** i **Servidor DNS** a `DC-JOAN11` (`192.168.11.10`), promocionant-lo com a primer controlador d'un bosc nou.

| Configuració realitzada | Valor aplicat | Per què s'ha configurat així |
| :--- | :--- | :--- |
| **Bosc i domini** | Bosc nou **`joan11.local`** (NetBIOS: **`JOAN11`**) | L'empresa té una única seu a Alcoi; un domini únic centralitza la gestió d'identitats i equips sense la complexitat de relacions de confiança entre múltiples dominis. |
| **Nivell funcional** | Windows Server 2025 | Habilita totes les millores natives de seguretat i autenticació Kerberos compatibles amb la resta de la infraestructura. |
| **DNS integrat en AD** | Zona directa `joan11.local` + zona inversa `11.168.192.in-addr.arpa` + reenviadors | Integrar la zona dins d'AD permet que es creen i actualitzen de forma dinàmica i segura els registres **SRV** i **A/PTR**, mentre els reenviadors resolen les consultes externes d'Internet. |
| **DNS de la interfície del servidor** | `127.0.0.1` / `192.168.11.10` | El controlador de domini s'ha de consultar a si mateix per localitzar els serveis del directori i no dependre de servidors DNS externs. |
| **Compte d'administració** | `JOAN11\administrador11` dins de **`Admins. del dominio`** | En promocionar el servidor, el compte local passa a ser compte del domini però no rep privilegis globals automàticament; afegir-lo a *Admins. del dominio* permet administrar el bosc amb un compte nominatiu propi. |

---

## 5. Comprovació dels registres DNS del domini i resolució interna

Un cop promocionat el servidor, s'ha verificat a la consola **Administrador de DNS** i per línia d'ordres (`Get-DnsServerResourceRecord`, `Resolve-DnsName` i `dcdiag /test:dns`) el funcionament de la resolució interna:

1. **Registres d'amfitrió (`A`) i punter invers (`PTR`):**
   * `joan11.local` (`A`) → `192.168.11.10`
   * `DC-JOAN11.joan11.local` (`A`) → `192.168.11.10`
   * `10.11.168.192.in-addr.arpa` (`PTR`) → `DC-JOAN11.joan11.local`
   * Registres dinàmics dels equips client units: `W11-CLIENT11.joan11.local` (`192.168.11.20`) i `W11-CLIENT11B.joan11.local` (`192.168.11.21`).
2. **Registres de servei (`SRV`) dins de `_msdcs.joan11.local` i `_tcp.joan11.local`:**
   * `_ldap._tcp.dc._msdcs.joan11.local` → apunta a `DC-JOAN11.joan11.local` (port `389`).
   * `_kerberos._tcp.dc._msdcs.joan11.local` → apunta a `DC-JOAN11.joan11.local` (port `88`).
   * `_gc._tcp.joan11.local` → apunta a `DC-JOAN11.joan11.local` (port `3268`, Catàleg Global).
3. **Verificació des del client (`W11-CLIENT11`):**
   * Executant `Resolve-DnsName DC-JOAN11`, el client resol directament `DC-JOAN11.joan11.local` (`Type: A`, `TTL: 3600`, `IPAddress: 192.168.11.10`) i el port `TCP 53` respon (`TcpTestSucceeded : True`).

---

## 6. Unitats Organitzatives (OU), usuaris ficticis, grups i estratègia de noms

### 6.1 Estratègia de noms documentada

Per mantindre l'ordre al directori, facilitar les cerques i evitar col·lisions d'identificadors s'ha aplicat una convenció normalitzada (sense accents, espais ni caràcters especials en els noms de xarxa):

| Tipus d'objecte | Regla de nomenclatura | Exemples aplicats | Per què s'usa aquesta regla |
| :--- | :--- | :--- | :--- |
| **Domini DNS / NetBIOS** | `<nom><lloc>.local` / `<NOM><LLOC>` | `joan11.local` / `JOAN11` | Identifica de manera inequívoca l'entorn individual i evita conflictes de noms a l'aula. |
| **Unitats Organitzatives (OU)** | `OU=<Seu>` → `OU=<Tipus>` / `OU=<Departament>` | `OU=Alcoi` → `OU=Usuaris`, `OU=Equips` (`OU=Administracio`, `OU=SAT`...) | Separa clarament usuaris, grups, servidors i equips departamentals per a aplicar GPO de manera ordenada. |
| **Usuaris (`sAMAccountName` / UPN)** | `inicial.cognom` / `inicial.cognom@joan11.local` | `a.gisbert` (`a.gisbert@joan11.local`) | Format curt, intuïtiu i estàndard en entorns corporatius que evita col·lisions entre persones amb el mateix nom. |
| **Grups de seguretat** | `<Departament>` (Grup Global de Seguretat) | `Direccio`, `Administracio`, `Comercial`, `Produccio`, `SAT` | Identifica directament cada àrea funcional per assignar permisos i pertinença d'usuaris sense ambigüitat. |
| **Equips client i servidor** | `<SO>-<ROL><LLOC>[Lletra]` | `DC-JOAN11` (`.10`), `W11-CLIENT11` (`.20`), `W11-CLIENT11B` (`.21`) | Permet reconéixer d'un colp d'ull el sistema operatiu, la funció i la ubicació de cada màquina. |

### 6.2 Jerarquia d'Unitats Organitzatives (OU)

S'ha desplegat l'estructura següent dins de `OU=Alcoi,DC=joan11,DC=local`, amb la **protecció contra eliminació accidental** activada:

```text
joan11.local
└── OU=Alcoi
    ├── OU=Usuaris
    │   ├── l.soler (Laura Soler)
    │   ├── m.vidal (Marc Vidal)
    │   ├── a.gisbert (Anna Gisbert)
    │   ├── p.ferrer (Pau Ferrer)
    │   └── j.molina (Jordi Molina)
    ├── OU=Equips
    │   ├── OU=Direccio
    │   ├── OU=Administracio
    │   ├── OU=Comercial
    │   ├── OU=Produccio
    │   └── OU=SAT
    ├── OU=Grups
    │   ├── Direccio
    │   ├── Administracio
    │   ├── Comercial
    │   ├── Produccio
    │   └── SAT
    └── OU=Servidors
```

* **Per què s'ha dissenyat així:**
  * **Usuaris centralitzats dins de `OU=Usuaris` i classificats mitjançant grups en `OU=Grups`:** En Active Directory, els permisos sobre carpetes compartides i recursos s'assignen sempre als **grups de seguretat**, no a la OU on es troba el compte. Mantindre tots els usuaris dins de `OU=Usuaris` simplifica el manteniment diari (si un treballador canvia de departament només cal canviar-lo de grup sense moure el seu objecte entre carpetes) i permet aplicar directives generals d'usuari d'un sol colp.
  * **Subdivisió departamental dins de `OU=Equips`:** Permet agrupar físicament les estacions de treball dels cinc departaments (`Direccio`, `Administracio`, `Comercial`, `Produccio` i `SAT`) per aplicar configuracions d'equip o programari específics per àrea, mentre que `OU=Alcoi` prepara el directori per a futures delegacions.

### 6.3 Grups de seguretat i usuaris ficticis creats

Dins de `OU=Grups` s'han creat els cinc grups globals de seguretat corresponents als departaments (`Direccio`, `Administracio`, `Comercial`, `Produccio` i `SAT`) i s'hi han incorporat els comptes d'usuari ficticis creats dins de `OU=Usuaris`:

| Usuari fictici | Login (`sAMAccountName` / UPN) | Ubicació (OU) | Grup de seguretat assignat (`OU=Grups`) |
| :--- | :--- | :--- | :--- |
| **Laura Soler** | `l.soler` / `l.soler@joan11.local` | `OU=Usuaris,OU=Alcoi` | `Direccio` |
| **Marc Vidal** | `m.vidal` / `m.vidal@joan11.local` | `OU=Usuaris,OU=Alcoi` | `Administracio` |
| **Anna Gisbert** | `a.gisbert` / `a.gisbert@joan11.local` | `OU=Usuaris,OU=Alcoi` | `Administracio` |
| **Pau Ferrer** | `p.ferrer` / `p.ferrer@joan11.local` | `OU=Usuaris,OU=Alcoi` | `Produccio` |
| **Jordi Molina** | `j.molina` / `j.molina@joan11.local` | `OU=Usuaris,OU=Alcoi` | `SAT` |

---

## 7. Unió de dos equips Windows 11 al domini i comprovació amb dos usuaris de grups diferents

S'han unit dos clients **Windows 11 Pro** compatibles al domini `joan11.local`:

* **Per què s'ha configurat `192.168.11.10` com a únic DNS en tots dos clients:** S'ha eliminat qualsevol DNS alternatiu extern de la targeta de xarxa perquè Windows 11 no envie consultes de localització de registres SRV (`_ldap._tcp.dc._msdcs.joan11.local`) fora de la xarxa interna, la qual cosa provocaria errors en la unió al domini.
* **Per què s'han reubicat els equips fora de `Computers`:** Per defecte AD crea els nous equips al contenidor genèric `CN=Computers` (on no es poden vincular GPO directament); moure'ls a les OU departamentals dins de `OU=Equips,OU=Alcoi` permet gestionar-los per departament.

1. **Primer equip client (`W11-CLIENT11` · `192.168.11.20`):**
   * Unit a `joan11.local` i reubicat a `OU=Administracio,OU=Equips,OU=Alcoi`.
   * **Prova d'inici de sessió:** Accés correcte amb l'usuària **`JOAN11\a.gisbert`** (`a.gisbert@joan11.local`), pertanyent al grup **`JOAN11\Administracio`**.
2. **Segon equip client (`W11-CLIENT11B` · `192.168.11.21`, clonació enllaçada generalitzada amb `Sysprep`):**
   * Unit a `joan11.local` amb SID propi i reubicat a `OU=SAT,OU=Equips,OU=Alcoi`.
   * **Prova d'inici de sessió:** Accés correcte amb l'usuari **`JOAN11\j.molina`** (`j.molina@joan11.local`), pertanyent a un grup diferent (**`JOAN11\SAT`**).

---

## 8. Política inicial de contrasenyes i bloqueig de comptes

S'ha configurat la política inicial de comptes a la **`Default Domain Policy`** (*Configuració de l'equip → Directivas → Configuració de Windows → Configuració de seguretat → Directivas de compte*), forçant la seua aplicació amb `gpupdate /force`:

* **Per què s'ha editat la `Default Domain Policy`:** En Active Directory, les directives de contrasenya i bloqueig de comptes del domini només tenen efecte sobre els usuaris del domini si s'apliquen a l'arrel del domini mitjançant aquesta GPO.
* **Paràmetres configurats i justificació:**
  * **Longitud mínima de contrasenya (`8` caràcters) i complexitat habilitada:** Exigeix claus robustes combinant majúscules, minúscules, números o símbols.
  * **Historial de contrasenyes (`5` recordades) i vigència (`90` dies màxim / `1` dia mínim):** Evita que els usuaris reutilitzen la mateixa contrasenya immediatament.
  * **Llindar de bloqueig (`5` intents no vàlids) i durada (`15` minuts):** Protegeix els comptes enfront de proves repetides de contrasenya però admet errors puntuals de tecleig.
* **Per què no es bloqueja l'administració:**
  1. En Windows Server, el compte integrat **`Administrador`** del domini (SID amb RID `-500`) està exempt per disseny del bloqueig de comptes per impedir deixar el domini sense administració.
  2. Fixar la durada del bloqueig en **15 minuts** (evitant el valor `0`, que bloqueja indefinidament fins a intervenció manual) garanteix que qualsevol bloqueig accidental en proves es recupere automàticament sense deixar l'entorn inoperatiu.

---

## 9. Consulta de tiquets Kerberos (`klist`), grups efectius i comparativa Autenticació vs. Autorització

### 9.1 Resultats verificats al client (`a.gisbert` a `W11-CLIENT11`)

Executant `klist` i `whoami /groups` en una consola d'usuari estàndard (`C:\Users\a.gisbert`) després d'iniciar sessió al domini:

1. **Tiquets Kerberos emmagatzemats en memòria cau (`klist` — 2 vals actius):**
   * **Val `#0` (TGT — *Ticket Granting Ticket*):**
     * *Client:* `a.gisbert @ JOAN11.LOCAL`
     * *Servidor:* `krbtgt/JOAN11.LOCAL @ JOAN11.LOCAL`
     * *Xifratge:* `AES-256-CTS-HMAC-SHA1-96` · *KDC:* `DC-JOAN11` · *Marques:* `forwardable renewable initial pre_authent name_canonicalize` (validesa de 10 hores).
   * **Val `#1` (TGS — *Ticket Granting Service*):**
     * *Client:* `a.gisbert @ JOAN11.LOCAL`
     * *Servidor:* `LDAP/DC-JOAN11.joan11.local/joan11.local @ JOAN11.LOCAL`
     * *Xifratge:* `AES-256-CTS-HMAC-SHA1-96` · *KDC:* `DC-JOAN11.joan11.local` (sol·licitat automàticament per consultar el directori i aplicar les directives de la sessió).
2. **Grups efectius al *token* de seguretat (`whoami /groups`):**
   * `JOAN11\Administracio` (Tipus: `Grup`, SID: `S-1-5-21-2468458634-1038337935-363128870-1114`) — confirma la pertinença efectiva al seu grup departamental.
   * `BUILTIN\Usuarios` (`S-1-5-32-545`), `NT AUTHORITY\Usuarios autentificados` (`S-1-5-11`), `NT AUTHORITY\Esta compañía` (`S-1-5-15`), `NT AUTHORITY\INTERACTIVE` (`S-1-5-4`) i `Todos` (`S-1-1-0`).

### 9.2 Comparativa: Autenticació vs. Autorització

| Criteri | Autenticació (*Authentication*) | Autorització (*Authorization*) |
| :--- | :--- | :--- |
| **Pregunta que respon** | **Qui ets?** (Comprova que l'usuari és qui diu ser) | **Què pots fer?** (Determina a quins recursos pot accedir) |
| **Moment del procés** | **Primer pas:** ocorre en introduir usuari i contrasenya a la pantalla d'inici de sessió de Windows 11 | **Segon pas:** ocorre un cop validada la identitat, cada vegada que l'usuari intenta obrir una carpeta, fitxer o servei |
| **Mecanisme a Active Directory** | Protocol **Kerberos**: el controlador de domini (`DC-JOAN11`) valida les credencials i entrega un tiquet xifrat (**TGT**) | **Access Token + ACL (NTFS/SMB)**: Windows comprova els **SID** dels grups del *token* de l'usuari enfront dels permisos configurats al recurs |
| **Evidència obtinguda** | Ordre **`klist`** (mostra el TGT `krbtgt/JOAN11.LOCAL` i el TGS `LDAP/DC-JOAN11.joan11.local`) | Ordre **`whoami /groups`** (mostra el SID del grup `JOAN11\Administracio` que habilitarà els permisos del departament) |

---

## Ampliació (`Apte+`): Integració d'un client Debian/Ubuntu amb `realmd` / `SSSD` i comparativa amb Windows 11

### 1. Sentit tècnic i empresarial d'integrar clients GNU/Linux en Active Directory

En entorns empresarials reals (com els departaments de **Producció** o **SAT**), sovint coexisteixen estacions de treball Windows amb equips o servidors GNU/Linux. Integrar Linux en Active Directory té ple sentit per tres motius:

1. **Identitat única centralitzada (*Single Source of Truth*):** Evita mantindre comptes locals separats (`/etc/passwd`) a cada equip Linux. Quan es contracta o es dona de baixa un treballador al domini `joan11.local`, l'alta o revocació d'accés s'aplica automàticament tant a Windows com a Linux.
2. **Seguretat i traçabilitat:** Elimina contrasenyes locals estàtiques compartides entre tècnics, unifica les polítiques de caducitat de contrasenyes i centralitza l'auditoria d'inicis de sessió mitjançant Kerberos.
3. **Interoperabilitat transparent amb recursos corporatius (*SSO*):** Mitjançant el tiquet Kerberos obtingut en iniciar sessió, l'usuari de Linux pot muntar recursos compartits SMB del Windows Server o autenticar-se en serveis interns sense tornar a introduir credencials.

### 2. Procediment tècnic d'integració amb `realmd` i `SSSD`

Sobre un client Debian/Ubuntu configurat amb DNS exclusiu cap a `192.168.11.10` i hora sincronitzada amb `DC-JOAN11`:

1. **Instal·lació dels paquets d'integració:**
   ```bash
   sudo apt update
   sudo apt install -y realmd sssd sssd-tools adcli krb5-user packagekit samba-common-bin oddjob oddjob-mkhomedir
   ```
2. **Descobriment del domini i unió a `joan11.local`:**
   ```bash
   realm discover joan11.local
   sudo realm join -U administrador11 joan11.local
   ```
3. **Creació automàtica del directori personal (`/home`) i restricció d'accés per grup:**
   ```bash
   sudo pam-auth-update --enable mkhomedir
   sudo realm permit -g SAT@joan11.local Administracio@joan11.local
   ```
4. **Verificació d'identitat i tiquets Kerberos al client Linux:**
   ```bash
   id a.gisbert@joan11.local
   su - a.gisbert@joan11.local -c "klist"
   ```

### 3. Comparativa: Client GNU/Linux (`realmd` + `SSSD`) vs. Client Windows 11

| Característica | Client Windows 11 Pro | Client GNU/Linux (`realmd` + `SSSD`) |
| :--- | :--- | :--- |
| **Mecanisme d'unió i autenticació** | Client nadiu de Windows (LSASS + Kerberos/NTLM). | Dimoni **`SSSD`** integrat amb **PAM** (autenticació), **NSS** (resolució d'usuaris/grups) i **Kerberos**. |
| **Format d'inici de sessió** | `JOAN11\a.gisbert` o `a.gisbert@joan11.local`. | `a.gisbert@joan11.local` (o `a.gisbert` si s'activa `use_fully_qualified_names = False` a `/etc/sssd/sssd.conf`). |
| **Aplicació de directives (GPO)** | **Suport natiu complet** (seguretat, escriptori, unitats de xarxa, instal·lació de programari). | **No aplica GPO natives de Windows** (SSSD només suporta control d'accés bàsic). La configuració es gestiona amb **Ansible**, **Puppet** o **ADsys**. |
| **Accés a carpetes compartides SMB** | Nadiu i automàtic mitjançant mapatge d'unitats (`\\DC-JOAN11\...`) amb tiquet Kerberos. | Mitjançant `cifs-utils` (`mount -t cifs -o sec=krb5`) o gestor de fitxers reutilitzant el tiquet Kerberos de la sessió. |
| **Eines d'administració remota** | Permet instal·lar **RSAT** per administrar gràficament AD DS, DNS i GPO des del lloc del SAT. | Administració per **SSH**, consola o eines web, sense consoles MMC natives de Windows. |

---

## Control d'abast i estat del projecte (Lliurament 2)

| Tasca del Lliurament 2 | Estat | Evidència / Detall |
| :--- | :--- | :--- |
| **1–3. Estudi teòric (conceptes AD, DNS/Kerberos/LDAP/NTLM i polítiques)** | **Executat** | Documentat als apartats 1, 2 i 3 |
| **4–5. Verificació inicial, instal·lació AD DS + DNS i registres del domini** | **Executat** | `DC-JOAN11` (`192.168.11.10`) promocionat a `joan11.local` amb zona directa, inversa i registres SRV/A/PTR |
| **6. OU departamentals, usuaris ficticis, grups i estratègia de noms** | **Executat** | Usuaris dins de `OU=Usuaris`, grups departamentals a `OU=Grups` i `OU=Equips` subdividida per departaments |
| **7. Unió de dos equips Windows 11 i prova amb dos usuaris de grups diferents** | **Executat** | `W11-CLIENT11` (`a.gisbert` · `Administracio`) i `W11-CLIENT11B` (`j.molina` · `SAT`) |
| **8. Política inicial de contrasenyes i bloqueig sense bloquejar admin** | **Executat** | `Default Domain Policy` (8 caràcters, 5 intents, 15 min) + protecció del compte `Administrador` |
| **9. Consulta de tiquets Kerberos (`klist`), grups efectius i comparativa** | **Executat** | Verificat TGT + TGS LDAP en `AES-256` i SID de `JOAN11\Administracio` amb `whoami /groups` |
| **Ampliació (`Apte+`). Integració GNU/Linux amb `realmd`/`SSSD` i comparativa** | **Executat / Documentat** | Estudi del sentit tècnic, procediment d'integració i taula comparativa amb Windows 11 |