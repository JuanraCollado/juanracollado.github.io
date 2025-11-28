!!! note "IMPORTANT"
    Aquestes pràctiques no són obligatòries, però sí recomanables per a poder realitzar els entregables (Aules).
    
    Per començar a fer aquestes pràctiques, es imprescindible haver completat les de la unitat 4.
---
## Pràctica 1 - Càlcul manual de costos en un entorn senzill d’AWS

Aquesta pràctica té com a objectiu que aprengues a **calcular manualment** el cost mensual aproximat d’un entorn bàsic a AWS, utilitzant les fórmules i conceptes vistos en la teoria.  

És un pas essencial abans de treballar amb AWS Pricing Calculator.


Treballarem amb un **entorn fictici**, similar al que es pot haver utilitzat en pràctiques o exercicis previs.

Suposem que tens la següent arquitectura:

- VPC pròpia
- Subxarxa pública
- Instància EC2 (t3.micro, Linux)
- Volum EBS de 20 GB (gp3)
- Trànsit eixida: 5 GB/mes
- S3 amb 5 GB d’arxius guardats


Utilitzarem els següents **preus orientatius** (aproximats i simplificats):

- **EC2 t3.micro (Linux):** 0,010 €/h  
- **EBS gp3:** 0,08 €/GB/mes  
- **S3 Standard:** 0,023 €/GB/mes  
- **Trànsit d’eixida a Internet:** 0,09 €/GB  

### Identifica les variables de cost del teu entorn

Completa la següent taula:

| Recurs | Variable de cost | Valor a utilitzar |
|--------|------------------|-------------------|



### Calcula el cost mensual de cada component

Aplica les fórmules apreses a la teoria

### Calcula el cost total mensual de l’entorn

Suma tots els coponents i trau el cost total de l'entorn mensual.

### Reflexió: quin és el component més car?

Respon les preguntes:

1. Quin recurs aporta la major part del cost mensual?  
2. Quin recurs és el més barat?  
3. Què passaria si la instància EC2 només funcionara 8 hores al dia?  
4. Què passaria si el trànsit d’eixida augmentara a 50 GB/mes?  
5. Quin recurs podria optimitzar-se fàcilment?

---

## Pràctica 2 - Creació del primer pressupost amb AWS Pricing Calculator

En aquesta pràctica utilitzaràs AWS Pricing Calculator per a crear una **estimació realista de cost** d’un entorn bàsic.  
L’objectiu és aprendre a configurar correctament els serveis, interpretar el resultat i entendre què impacta més en el cost mensual.

!!! note "IMPORTANT"
    Abans de començar aquesta pràctica has d’haver completat la pràctica 1

### Creem el presupost i afegim el EC2

- Vés a **https://calculator.aws** i crea un nou presupost (estimació)
- A la finestra “Add service”, busca **EC2**.  
- Fes clic en **Amazon EC2**, i després fes clic en **Configure**.  
- Ara estàs en la pantalla de configuració d’EC2.
- Configura el següent:
    - Al menú desplegable “Region” -> *EU (Ireland) – eu-west-1* 
    - Sistema operatiu -> *Linux*  
    - Tipus d’instància -> *t3.micro*
    - Càrrega de treball -> *Constant use* (simularem 24/7, 720 hores)
    - EBS -> *gp3 de 20GB*
    - Podem triar l'opció de pagament que més ens interesse (total, no anem a pagar 🤑)
- Agreguem el servei al nostre presupost i tornem a la nostra estimació, on podem veure un resum del cost mensual i anual.

<img src="../../assets/u5/p2_1.png" alt="p2_1" class="centered-image-50"/>

---
### Afegim el S3

- Afegim ara el servei S3
- Configurem 5 GB per mes d'emmagatzenament.
- De moment no configurarem sol·licituds.
- En *datos devueltos* configurarem 5 GB per mes.
- Ho afegim al presupost i ja tenim un primer presupost.

Es pot provar a canviar de regió i veure com els preus canvien.

A partir d'ací, seguiríem introduïnt tots els components de la nostra infraestructura (IGW, NGW, IP's elàstiques, etc. fins tindre un presupost complet abans de començar a implementar-lo).

---

