Siamo arrivati al nostro progetto che si presenterà così:

![image](https://user-images.githubusercontent.com/84046448/168473813-f6ed15f0-d462-443a-bd5a-39db9aeaffcc.png)

A sinistra recatevi sulla cartella Marlin e aprite il file `Marlin/FlyingBearGhost_Custom_config.h`

![image](https://user-images.githubusercontent.com/84046448/168473840-96eef345-4ca8-4fb9-b69e-fb9d68776666.png)
![image](https://user-images.githubusercontent.com/84046448/168473847-1e63d1e1-341c-4e43-901f-6e7dfc3dfb17.png)

![image](https://user-images.githubusercontent.com/84046448/168473886-b4055e77-f2de-4776-87c4-9c2abf04e083.png)

Questo è il file di configurazione **CUSTOM**, di nostra creazione, per semplificare l'inserimento dei parametri, specialmente per i meno esperti. 
Con questo file, potremo configurare tutte le cose più importanti senza uscire pazzi andando in giro a cercare il codice di nostro interesse. 
Da qui avremo una Build completamente funzionante e senza errori! 

**_Questo file è studiato appositamente per agevolare le configurazioni delle flyingbear, con altre stampanti sarà necessario effettuare ulteriori modifiche_**

## Scheda Madre
La prima cosa da fare come da figura, è scegliere la nostra **Scheda Madre**. 
**_Attenzione_**
questa è una cosa molto importante!!! 
![image](https://user-images.githubusercontent.com/84046448/168474010-bd27feb3-24a1-45dc-8764-a83347e8c9dc.png)
Nel mio caso, la Scheda Madre è la prima selezionata. 
Per selezionare una dicitura, basta soltanto rimuovere i due segni `//` prima del `#define` o se vogliamo deselezionare, aggiungere i due segni `//` sempre prima del `#define`. 
in modo tale da non avere commentata l'unica scelta corretta.

### file platformio.ini
nel file `platformio.ini` assicurarsi che sia settata la scheda madre corretta.

![image](https://user-images.githubusercontent.com/84046448/168478147-90cd8238-b5d5-4185-92ca-f7382d1a482a.png)

Per dubbi si può verificare cosa riportano sul firmware rilasciato dal produttore delle schede madri MKS.
[makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware](https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware)
questa versione del firmware è una evoluzione basata su quella versione.


## Modello
A questo punto selezioniamo il modello della nostra stampante! **GHOST 5** o **GHOST 4S**. 

![image](https://user-images.githubusercontent.com/84046448/168474118-6cd91985-66c8-4e8e-9f17-70f894ba0270.png)

## BLTouch
Scegliamo se abilitare anche il **BL-TOUCH** o meno, ricordandoci sempre di togliere i due `//`. 

![image](https://user-images.githubusercontent.com/84046448/168474167-27e17056-8e7c-4f18-a05f-eafca92f9381.png)

Se non disponete del sensore di livellamento, potete anche tralasciare questo settaggio senza abilitarlo, ovvero, senza togliere i due `//` davanti al `#define`. 

In caso di dubbi vi rimando a controllare sul nostro **GitHub**. 
[https://github.com/ItalyMakers/Sezione-Guide](https://github.com/ItalyMakers/Sezione-Guide) o a scaricare la nostra **App per Windows** dove troverete tutte le Guide e non solo. 
**[Drive Italy Makers](https://drive.google.com/file/d/1anYiOt0ZhEe7vuPN4HocEFmBU0Hpcaee/view?fbclid=IwA R0knxfSv2G0JMZaUoQJfPpJHJrkuIiVChCER4zpcd3fmWVfuOnahfx50aM)**

Per chi ha il sensore, deve inserire **l’offset**, ovvero la distanza tra punta del nozzle e punta del sensore blTouch. Le coordinate solitamente vengono date da chi ha progettato il support per il **BL-TOUCH**. 

![image](https://user-images.githubusercontent.com/84046448/168474746-94528b01-293e-41ca-9d44-b62b7c816b6d.png)

Nel mio caso le mie coordinate sono **55**. Nel vostro potrete avere ulteriori coordinate da inserire con il (`-`) davanti. Dipende tutto dal supporto che avrete utilizzato. 

ultima "chicca" presente solo in questo firmware, per ora, è la doppia regolazione con **bltouch** **e manuale**
![image](https://user-images.githubusercontent.com/84046448/168475165-5ad877a7-c565-43f3-8c67-52e50309c6fa.png)

ablitando questa riga sarà possibile avere sia la calibrazione manuale che BLtouch assieme, così da rendere le micro-correzioni dell'asse Z infinitesimali
```c++
  // permette la calibrazione manuale oltre che tramite BLTOUCH
  #define FBGHOST_ADD_5_POINTS
```
 


## Drivers
Adesso rechiamoci nella sezione dei Driver e selezioniamo quelli che abbiamo sulla nostra scheda madre. Anche qui per facilitare le cose, DAVIDE ZAVATTERO, ha creato alcuni **custom** già pronti. 

![image](https://user-images.githubusercontent.com/84046448/168474222-61052492-dc01-4d73-bfd8-878d1faa80a9.png)

Come si può notare, troviamo la prima voce `FBGHOST_DRIVER_CUSTOM_CONF`, se vogliamo configurare manualmente i nostri Driver TMC, magari perché abbiamo delle configurazioni particolari, oppure possiamo procedere abilitando quelli già pronti. 
Ad esempio, se abbiamo solo **A4988**, andremo ad abilitare la seconda riga e così facendo per le altre! **Ricordatevi che soltanto una delle cinque a vostra disposizione può essere abilitata**. 

### Configurazione Custom
Se avete deciso di utilizzare la prima, ossia la configurazione custom dovrete andare ad inserire manualmente i driver e le direzione.
Dobbiamo andare poco più giù, si abiliterà il seguente **blocco di codice**. 

![image](https://user-images.githubusercontent.com/84046448/168474295-64669be0-74b4-44c8-aac2-7a31edd66c94.png)

Qui possiamo inserire manualmente i nostri DRIVER TMC. 
Come si nota dalla figura, i miei sono: 

**X = TMC2209_STANDALONE**

**Y = TMC2209_STANDALONE**

**Z = TMC2208_STANDALONE**

**E0 = TMC2209_STANDALONE**

**OVVIAMENTE** ognuno di voi, dovrà inserire i propri. 

Proseguendo con la nostra guida, adesso dopo aver impostato i **DRIVER TMC** dobbiamo controllare il senso di marcia dell’asse **Z** e quello di **E0** ovvero l’estrusore. 

![image](https://user-images.githubusercontent.com/84046448/168474462-b21e7019-42a6-4c1b-b212-a7d5cbf9e6a8.png)

Se per **E0** ed asse **Z** avete sostituito i driver **TMC** con i **2208/2209**, quindi non vi ritrovate più i fastidiosissimi **A4988**, allora bisogna anche invertire il senso di marcia. 

Quindi nelle ultime due voci, dobbiamo inserire “true” ed eliminare il “false”, così come codice di esempio:

```C++
#define FBGHOST_INVERT_Z_DIR  true
#define FBGHOST_INVERT_E0_DIR true
``` 

# Step/mm
Adesso possiamo passare allo step successivo e inserire gli step dei motori che usiamo normalmente anche con il **FW stock**. Probabilmente non tutti hanno corretto gli step, molti avranno lasciato quelli standard di fabbrica. Per chi li ha sostituiti, sa già di cosa parliamo… 
Per tutti gli altri potete lasciarli standard e cioè **80 80 400 400** che sarebbero asse **X, Y, Z, E0**. Per chi li ha sostituiti, basta soltanto cambiare i valori con i vostri.

# temperature di default
Possiamo passare anche a dei piccoli custom se vogliamo, come ad esempio le impostazioni di preriscaldamento sia del **PLA** che del **PETG**. 
![image](https://user-images.githubusercontent.com/84046448/168474805-ec111c8c-8bd6-49e6-b395-f146247d95b7.png)

Come si vede in foto, abbiamo: 
**PLA**
**200° per Hotend**
**65° per il Piatto**

**PETG**
**235° per Hotend**
**75° per il Piatto**

Questi valori li potete impostare a vostro piacimento a seconda delle vostre preferenze di temperature che usate per stampare i vostri Materiali. 
potete cambiare anche le label, se ad esempio volete mettere temperature di default per **ABS** e **TPU** basterà modificare anche la dicitura nella label.

# Ultimi settaggi
Ultima cosa che vi consiglio è quella di disabilitare il **preriscaldamento** del Nozzle per fare la calibrazione del piano con il sensore di livellamento! 

![image](https://user-images.githubusercontent.com/84046448/168474990-99099dcb-87ce-499d-aaf2-01cb506f7898.png)

Come da foto, basta mettere `//` prima del `#define`. 
Chi ha sul piano in vetro un tappetino magnetico, tipo **SOOWAY** o simili, il consiglio è di disattivare il **preriscaldamento del nozzle** per il semplice motivo che potrebbe rovinarlo…Infatti quando poi si dovrà impostare **l’offset** dopo la tastatura del piatto con il sensore di livellamento, il **Nozzle** si fermerà al centro del piatto e con i tasti **– Z e +Z** si dovrà regolare l’altezza con il classico metodo del fogliettino di carta fin quando il **Nozzle** non farà leggermente attrito… Insomma, una sorta di livellamento dei 4 punti ma qui si fa soltanto al centro per dare **l’offset**. Fatto quello poi si può salvare la MESH e il gioco è fatto. Quindi perché disabilitare, per chi ha sul piano un tappetino magnetico, il preriscaldamento? Perché il nozzle caldo a 200° potrebbe, se non state attenti, rovinare il tappetino e renderlo inutilizzabile!!! 
Per chi invece ha il vetro originale o il piatto in PEI, può tranquillamene lasciarlo invariato. 
Abbiamo finito con le configurazioni…adesso se avete fatto tutti i passaggi senza errori, possiamo passare alla compilazione