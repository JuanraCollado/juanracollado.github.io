!!! note "IMPORTANT"
    Aquestes pràctiques no són obligatòries, però sí recomanables per a poder realitzar els entregables (Aules).
    
    Per començar a fer aquestes pràctiques, es imprescindible haver completat les de la unitat 3.
---
## Pràctica 0 - Preparació de l'entorn

🎯 Objectiu: Crear un entorn bàsic per a les pràctiques d'aquesta unitat.

- Crea una VPC amb CIDR 10.0.0.0/16 i una subxarxa pública.
- Afegix un Internet Gateway i una taula de rutes amb sortida a Internet.
- Llança una instància EC2 (Amazon Linux) amb accés SSH.
- Crea un Security Group que permeta:
    - SSH des de la teua IP.
    - HTTP (port 80) per a proves amb exida a qualsevol destí (0.0.0.0/0).

---

## Pràctica 1 - El primer bucket

En aquesta pràctica crearem el nostre primer bucket. Per fer-ho, accedirem a la secció S3 del nostre panell de control i crearem un bucket amb les opcions per defecte:

- Dona-li un nom únic (per exemple: bucket-alumne-nomcognom).
- Deixa la regió per defecte.
- Assegura’t que l’accés públic està bloquejat.

<img src="../../assets/u4/p1_1.png" alt="p1_1" class="centered-image-80"/>


- Puja un arxiu senzill (fitxer.txt o index.html) i observa què mostra la consola després de la pujada.
    - Per fer-ho, accedeix al bucket i ahi voràs l'opció.
- Si accedim al fitxer que acabem de pujar, podrem vora tota la informació sobre aquest.

Fixa’t en:

- La secció *Storage class* on ens indica el tipus d'emmagatzematge que gasta el fitxer.
<img src="../../assets/u4/p1_3.png" alt="p1_3" class="centered-image-50"/>

- Les metadades automàtiques que AWS ha afegit.
- La URL de l’objecte.

Intenta accedir a la URL: què passa?

- Efectivament, Amazon bloqueja per defecte l'accés públic. Seria perillós deixar-ho obert per defecte.

<img src="../../assets/u4/p1_2.png" alt="p1_2" class="centered-image-80"/>


---

## Pràctica 2 - Lifecycle del bucket

Continuan amb la pràctica anterior, anem a modificar el plan d'emmagatzenament a un més car. Després, configurarem el cicle de vida per a que quan pasen 30 dies canvie el plan a un més barat.

- Comencem canviant el pla a Stantard-IA desde la secció de *Storage class*
<img src="../../assets/u4/p2_1.png" alt="p2_1" class="centered-image-50"/>

- Desde la finestra del bucket (no del fitxer), accedim a la pestanya *Management* i crearem una regla de cicle de vida *Create Lifecycle Rule*
    - Es poden configurar moltes característiques i filtres per a qui aplica la regla (o aplicar-la a tot el bucket)
    - Nosaltres seleccionarem a quin plan volem canviar i a quants dies volem fer-ho.
    <img src="../../assets/u4/p2_2.png" alt="p2_2" class="centered-image-80"/>
    

---

## Pràctica 3 - S3 amb una web estàtica

Un dels usos que se li pot donar a S3 es el d'allotjar una web estàtica.
Per fer-ho, pujarem al bucket creat el contingut de la carpeta static del repositori que hem gastat en unitats anteriors:
```
https://github.com/JuanraCollado/octopus-underwater-app
```

Ara sols falta indicar-li a AWS que és una web. Per fer-ho, anirem a la secció *Static website hosting* i editarem indicant quin és el fitxer index.

<img src="../../assets/u4/p3_1.png" alt="p3_1" class="centered-image-80"/>

I accedir a la web utilitzant la URL que ens proporcionen:
<img src="../../assets/u4/p3_2.png" alt="p3_2" class="centered-image-80"/>

!!! info "Recorda"
    Recorda que per poder accedir a fitxers del bucket, aquest ha de ser públic (per defecto no ho és).

Per fer el bucket públic, ho desactivem des de permissions com ho hem fet a la P1 i a la secció *Bucket Policy*, obrirem l'editor i pegarem aquesta política sustituint el nom del bucket. Aquest fragment de codi permetrà que l'accés als elements del bucket siga possible (gràcies al *GetObject*)

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bucket-juanra-collado/*"
    }
  ]
}
```

I ja tindrem la nostra web estàtica desplegada directament a un S3 sense necessitat de cap EC2 (i per tant més barat).


Si volguerem permetre que ademés de poder llegir del bucket es poguera escriure, caldria afegir altra action. Existeixen moltes actions:
```
...
    "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
    ]
...
```


---

## Pràctica 4 - Enllaçar recurs S3 des de una pàgina web

Altra forma de gastar S3 és per emmagatzemar recursos estàtics als quals podem fer referència des de la nostra web.

- Imatges
- Videos
- Audios
- Fitxers
- I molt més.

Per fer-ho, tan sols caldria utilitzar la URL de S3 a l'hora d'enllaçar el recurs:
```
<img src="http://web-nomcognom-u4.s3-website-us-east-1.amazonaws.com/logo.png" alt="Logo des de S3">
```

!!! note "Accés des d'EC2 a S3 — Públic o privat?"
    Encara que **S3 i EC2 siguen serveis d’AWS**, no comparteixen la mateixa xarxa privada.  
    El servei **S3 no viu dins de la teua VPC**, sinó que és **global i extern**.  

    Açò implica que, **si el bucket és privat**, una instància EC2 **no podrà llegir-ne els fitxers** llevat que:
    
    * **Tinga un rol IAM associat** amb permisos per accedir-hi (`s3:GetObject`), o  
    * **S'haja creat un VPC Endpoint** per a S3 (no disponible a AWS Academy).

    Com que al laboratori de **AWS Academy** no és possible cap d'aquestes dues opcions,  **els fitxers que vulguem mostrar des de la nostra web EC2 han de ser públics** (per política o ACL).

    En entorns reals, aquesta configuració es faria d'una manera més segura mitjançant **IAM Roles**, evitant que els objectes siguen públics i mantenint l'accés restringit a les instàncies autoritzades.



---
## Pràctica 5 - Integració de S3 amb Lambda

En la práctica 5 de la unitat 4 varem crear una funció Lambda que s'executava cada vegada que ocurria un event determinat. L'objectiu d'aquesta pràctica és configurar el bucket per a que quan ocurrisca un event de tipus creació d'objecte, execute una lambda determinada.

Per fer-ho:
1. Crearem una funció Lambda que escriga en consola y al cos de la web (com a la pràctica 5 de la unitat anterior), el missatge *S'acaba de pujar un fixer al bucket*.
2. Una vegada creada i funcionant, anirem a S3 → Properties → Event notifications → Create event notification.
3. Marcarem com a esdeveniment *All object create events* i triarem com a destinació la funció Lambda que acabem de crear.
4. Prova a pujar un fitxer i comprova que la funció Lamba està sent executada revisant logs com ho feiem a la unitat anterior.

---

## Pràctica 6 - Gestió de volums EBS

En aquesta pràctica veurem com crear, associar i muntar un volum EBS a una instància EC2 i com podem començar a fer ús d'ell.
A continuació, veurem com podem crear una còpia d'aquest i emmagatzemar-la en S3 per després poder tornar a gastar-la i per últim com eliminar aquest volum.

### Creació d'un nou volum

- A la consola d'AWS, *EC2->Elastic Block Store -> Volumes*
- Create Volume
- Posem els valors que dessitgem
<img src="../../assets/u4/p6_1.png" alt="p6_1" class="centered-image-80"/>
- I premem el botó per crear-lo

### Associar volum a una instància EC2

- Seleccionem el volum creat previament i premem *Actions->Attach Volume*
- Triem la instància EC2
- Seleccionem quin "nom" volem gastar per al nostre volum i premem *Attach*. Compte perquè alguns dels noms ja estan sent usats pel propi SO i ens mostrarà un missatge d'error. Assegureu-vos de triar un que no done error.
- Premem en Attach

!!! info "Recorda"
    Un volum EBS només es pot muntar en una instància  dins de la mateixa AZ.

<img src="../../assets/u4/p6_2.png" alt="p6_2" class="centered-image-80"/>

És important que ens fixem en el missatge que ens apareix en la part inferior que diu:
```
Newer Linux kernels may rename your devices to /dev/xvdf through /dev/xvdp internally, even when the device name entered here (and shown in the details) is /dev/sdf through /dev/sdp.
```

Bàsicament el que ens està informant és que quan arranquem el EC2, si aquest esta en una de les noves versiones de Linux, no el vorem amb el nom que hem seleccionat ja que internament els nous Kernels el renombren. Per tant, cal tenir en compte en lloc de veure */dev/sdX* veurem */dev/nvmeXn1* o */dev/xvdX*


### Muntar el volum dins de la instància EC2

- Connectat per SSH a la instància
- Llista els discs disponible i veuras que tens el principal del SO i el que acabes de crear, identificat en aquest cas com a 
*nvme1n1*. 
```
lsblk
```

<img src="../../assets/u4/p6_3.png" alt="p6_3" class="centered-image-80"/>


- Crea una partició i dona-li format
```
sudo mkfs -t ext4 /dev/nvme1n1
```

!!! info "Altres opcions"
    - Pots fer servir xfs si vols un sistema de fitxers més robust per a dades grans o BD.
    - No cal fer aquest pas si el volum és una còpia d’un altre (snapshot).


- Creem un punt de muntatge i muntem el volum
```
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
```

- Comprovem que tot està OK
```
df -h
```

<img src="../../assets/u4/p6_4.png" alt="p6_4" class="centered-image-80"/>

Ara ja es pot utilitzar el volum (muntat en la carpeta /data) com espai extra per a la nostra EC2.

### Snapshots i restauracions

Els snapshots són còpies de seguretat del teu volum EBS, emmagatzemades a S3. Permeten restaurar o clonar volums fàcilment.

- Ves a *EC2 → Elastic Block Store → Volumes*

- Selecciona el teu volum i tria *Actions → Create snapshot*

- Escriu una descripció i fes clic a *Create snapshot*

- Ves a Snapshots per veure l’estat. Quan estiga “completed”, ja pots utilitzar-lo per crear un nou volum.

!!! tip "Com funciona realment"
    Els snapshots són incrementals: només es guarden els blocs que han canviat des de l’últim snapshot.

### Eliminar i desassociar volums

Per gestionar costos, és important eliminar recursos no utilitzats:

- Desmunta el volum dins de la instància:
```
sudo umount /data
```

- Desassocia’l des de la consola *Actions → Detach volume*

- Si ja no el necessites, selecciona’l i fes *Delete volume*

---

## Pràctica 7 - Persistència en EBS

- Crea un volum nou i munta'l a una carpeta */practica7*
- Crea un document dins de la carpeta amb el teu nom
- Crea un snapshot
- Desmunta i elimina el volum
- Restaura'l el volum des del snapshot (és com la creació però seleccionant el snapshot al desplegable) i comprova si el fitxer està.