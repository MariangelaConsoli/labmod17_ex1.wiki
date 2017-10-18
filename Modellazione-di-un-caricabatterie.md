# INTRODUZIONE 
### L'oggetto da realizzare è un caricabatterie.
### Per realizzarlo in 3ds Max bisogna importare prima di tutto le immagini nei piani PV e PL in modo da avere i riferimenti mantenendo le reali proporzioni dell'oggetto.

# INSERIMENTO IMMAGINI DI RIFERIMENTO
### Per inserire le due foto bisogna creare due piani che abbiano la stessa dimensioni in pixel della foto.
### Dal menù "Create"--> Standard Primitivies --> Object Type --> Plane. Successivamente bisogna cambiare i valori dei parametri in larghezza e altezza a seconda dei pixel dell'immagini che abbiamo.
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/1_872514.JPG)

### Dopo di che, per inserire le immagini nei piani, bisogna assegnare il materiale con il comando "Material Editor" e inserire le immagini nei rispettivi piani verticale e orizzontale.
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/2_872514.JPG)

# REALIZZAZIONE CARICABATTERIE 
## I primi solidi
### Si può notare che il caricabatterie a 3 forme principali:
### - Il parallelepipedo di base rettangolare
### - Il parallelepipedo sovrastante con base esagonale
### - I due cilindri per l'attacco alla corrente
### Per realizzarli quindi bisogna creare 2 box (cercando di rispettare le dimensioni delle foto di riferimento) e due cilindri. 

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/3_872514.JPG)

In un secondo momento si andrà, invece, a perfezionare i solidi con le loro forme, curve, ecc.

## Sovrapposizione dei solidi
### Per fare in modo che i solidi si sovrappongono in modo preciso e si uniscano creando un unico solido bisogna attivare gli snap "Perpendicular, face, center face, edge/segment, midpoint" e posizionare il box più piccolo al di sopra di quello più grande. Per accertarsi che siano centrati è bene allineare i due solidi con il comando "Allign" con le seguenti opzioni attive: 

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/4_872514.JPG)

### Stessa cosa ripeterla anche con i cilindri e con le sfere realizzate successivamente e sovrapposte sui cilindri per creare le rotondità degli attacchi.
### Dopo di che si selezionano tutti i solidi e per fare in modo che siano tutti posizionati in modo simmetrico tra loro, scegliere dal menù Modifiers->Mesh Editing->Symmetry e applicarla sia sull'asse x e y

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/5_872514.JPG)

## Parallelepipedo a base esagonale
### Il parallelepipedo a base esagonale si realizza modificando i segmenti all'interno del box. In questo caso bisogna portare a 2 il valore "Height Segs" nel menù dei parametri.
In questo modo si viene a creare un segmento che divide in due parti il parallelepipedo. Per andare a formare la forma di esagono, con lo Snap attivo su Vertex, selezionare il segmento al lato del parallelepipedo e spostarlo in corrispondenza della metà del parallelepipedo inferiore (Saranno visibili le linee di simmetria attivate precedentemente)

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/6_872514.JPG)

## Arrotondamento angoli e creazione curve
### Per smussare gli angoli è necessario inserire più swift loop e posizionarli in base a quanto sia accentuate o meno le rotondità dell'oggetto. Negli angoli più tondi saranno di meno, mentre negli angoli più spigolosi e con curve a minor raggio gli swift loops saranno di numero maggiore e posizionati più vicini tra loro.
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/7_872514.JPG)

### Dopo aver posizionato gli sfiwt loop, selezionare il comando turbo smooth che arrotonderà i lati dei solidi.
### Per creare invece la rientranza del caricabatteria sulla faccia laterale bisogna creare una capsula tramite il comando "Create" -->Extended Primitives--> Capsule. Successivamente impostare il raggio e la lunghezza desiderata in base al riferimento delle immagini, dopodiche per far sì che la cavità raggiunga la profondità corretta scalare la capsula lungo gli assi x e y con il comando "Scale" in modo tale da deformarla leggermente.

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/8_872514.JPG)

### Attraverso gli snap utilizzati anche precendentemente nella sovrapposizione dei box, spostare la capsula sulla superficie creando una leggera intersezione tra le due superfici. 

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/9_872514.JPG)

### Selezionando il box, dal menu "Create" selezionare "Compound" e poi "Boolean". Dal menù "Operand Parameters" cliccare sul comando Subtract e subito dopo dal menù laterale "Boolean Parameters"-->"Add Operands" e selezionare dal menù di sinistra il livello della capsula. Ciò permette la sottrazione booleana cioè si andrà a creare l'incavo dovuto all'intersezione dei due solidi.

![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/10_872514.JPG)

Con quest'ultimo passaggio la realizzazione del caricabatterie su 3DS max è terminata.
