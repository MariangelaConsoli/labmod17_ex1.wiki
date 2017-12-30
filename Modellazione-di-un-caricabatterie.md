# INTRODUZIONE 
### L'oggetto da realizzare è un caricabatterie.
### Per realizzarlo in 3ds Max bisogna importare prima di tutto le immagini nei piani PV e PL in modo da avere i riferimenti mantenendo le reali proporzioni dell'oggetto.

# INSERIMENTO IMMAGINI DI RIFERIMENTO
### Per inserire le due foto bisogna creare due piani che abbiano la stessa dimensioni in pixel della foto.
### Dal menù "Create"--> Standard Primitivies --> Object Type --> Plane. Successivamente bisogna cambiare i valori dei parametri in larghezza e altezza a seconda dei pixel dell'immagini che abbiamo e inserire le foto con l'assegnazione dei materiali.


# REALIZZAZIONE CARICABATTERIE 
## I primi solidi
### Si può notare che il caricabatterie a 3 forme principali:
### - Il parallelepipedo di base rettangolare
### - Il parallelepipedo sovrastante con base esagonale
### - I due cilindri per l'attacco alla corrente
### Creare quindi un box che rispetti le dimensioni della parte più grande (quella inferiore) del caricabatterie facendo riferimento alle immagini.
### Selezionare uno degli edge più corti della faccia superiore e utilizzare comando "Alt+R" di Taglio. Dopo con l'opzione Connect Setting creare due segmenti che saranno 2 dei 4 lati per la base del 2 solido. 
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/1.JPG)

### Ripetere la stessa cosa partendo questa volta dal bordo più lungo, creando così altri due nuovi tagli e distanziarli.
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/2.JPG)

### Selezionare la faccia interna e estruderla 
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/3.JPG) ![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/4.JPG)

### Sempre con lo stesso procedimento usato precedentemente, creare un taglio al centro del box
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/5.JPG)

### Selezionare gli edges ai lati del box superiore e spostarli in modo da creare la forma esagonale della parte superiore del carica batterie
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/6.JPG)

### Per creare la porta usb nella faccia inferiore del box, inserire dei loop nella faccia interessata per delimitare le facce della porta usb e con il comando Inset creare la faccia per il componente metallico della porta usb

### Estrudere verso il basso i "polygon" dell'incavo della porta usb lasciando più alta quella del componente metallico.
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/7.JPG)

### Per realizzare i due spinotti del caricabatterie, ho innanzitutto creato un cilindro di raggio e altezza proporzionati a quelli del caricabatterie.
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/8.JPG)

### Dopo di che, ho inserito diversi swift loop sulla "testa" del cilindro, in modo da averne di più vicino al perimentro e man man più distanti mentre ci avviciniamo verso il centro
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/9.JPG)

### In questo modo, andando a spostare i loop concentrici sull'asse y si verrà a formare la parte finale tonda della spina
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/10.JPG)

### Successivamente ho clonato il cilindro e ho spostato entrambi sulla superificie del caricabatterie con l'aiuto degli snap
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/11.JPG)

### Ora per creare la rientranza sulla faccia del caricabatterie creare una mesh come quella in figura con l'inserimento di loop e successivamente con lo spostamento dei vertici
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/12.JPG)

### Creare nuovi loop più o meno distanti a seconda delle rotondità che vogliamo ottenere con il comando TurboSmooth (Iteration 3).
![](https://github.com/MariangelaConsoli/labmod17_ex1/blob/master/img/tutorial/13.JPG)
### Con quest'ultimo passaggio la realizzazione del caricabatterie su 3DS max è terminata.
