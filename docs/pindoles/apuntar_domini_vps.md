# PF - Com apuntar un domini a la IP d’un servidor

En esta píndola formativa aprendrem a configurar el DNS d’un domini perquè apunte a la IP d’un servidor, de manera que el domini mostre el contingut del nostre projecte web.

Els **conceptes són generals** i **funcionen igual en qualsevol proveïdor de hosting o dominis**.  
En els exemples utilitzarem **IONOS**, perquè és el proveïdor emprat al mòdul, però **els passos i la lògica són equivalents** en la resta de plataformes (Hostinger, DonDominio, Cloudflare, etc.).

<img src="../../assets/pindoles/p2_1.png" alt="p2_1" class="centered-image-30"/>

---

## 1. Requisits previs

Abans de començar, assegura’t que:

- Tens un domini (contractat amb qualsevol proveïdor)
- Tens un servidor (VPS) amb una IP pública
- Coneixes la IP del servidor
- És accessible per IP. Si no funciona per IP, no ho farà per domini.

!!! note "Concepte previ: DNS"
    El **DNS (Domain Name System)** és el sistema que tradueix noms de domini (`exemple.com`) en adreces IP (`1.2.3.4`). 


---

## 2. Accés a la configuració DNS

En el proveïdor on tens contractat el domini:

1. Accedeix al **panell de control**
2. Entra a la secció de **Dominis**
3. Selecciona el **domini** que vols configurar
4. Accedeix a la **configuració DNS**

!!! note "Ionos"
    En *Ionos* els passos són: Dominios y SSL -> Domini -> DNS

<img src="../../assets/pindoles/p2_2.png" alt="p2_2" class="centered-image-80"/>

!!! note "DNS personalitzats"
    Aquesta configuració sols funciona si gastem els DNS del propio proveidor. Si gastem DNS personalitzats, els canvis que anem a fer no tindran efecte.

---

## 3. Afegir registre *A*

Per apuntar un domini a una IP s’utilitza un registre de tipus *A*.

Crearem un nou registre al nostre DNS amb les següents característiques:

- Tipus: A
- Nom/Host: @
- IP: La del servidor
- TTL: Ho deixem per defecte

<img src="../../assets/pindoles/p2_3.png" alt="p2_3" class="centered-image-50"/>


Amb açò ja haurem aconseguit que el nostre domini apunte a la IP del nostre servidor i que, per tant, siga accessible utilitzant el nom del domini.

!!! note "Aplicació dels canvis"
    Els canvis no són immediats. Cal que passen un temps per a que el DNS propague la seua configuració

---

## 4. Afegir registre *CNAME* (opcional)

Si volem que el nostre domini també siga accessible posant *www* abans del nom de domini, caldrà crear un registre de tipus *CNAME*. Aquest crea un enllaç al nostre registre de tipus *A*.

La configuració és molt simple:

- Tipus: CNAME
- Nom/Host: www
- Apunta/Link: url del domini
- TTL: per defecte

<img src="../../assets/pindoles/p2_4.png" alt="p2_4" class="centered-image-50"/>
