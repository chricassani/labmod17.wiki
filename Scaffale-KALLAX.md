# Vite 104321

Creazione di una Molla (Spring) - menù Object Type - Dynamic Object

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/spring.JPG)

Impostare Height, Diameter, Turns, Seg/Turns con le misure della vite. Per una vite che abbia un foro esagonale, segnare 6 sul parametro Seg/Turns. Il parametro Diameter / Round Wire = 1 e Slides = 4

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura2.JPG)

Eliminare i bordi interni della figura generata: Edit Poly -> Edges

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura3.JPG)

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura4.JPG)

Connettere la prima faccia superiore della molla con quella subito sotto: Edit Poly -> Edges e si selezionano i lati più vicini delle due facce.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura5.JPG)

* Con il comando Bridge creare la faccia congiungente i due spigoli. Ripetere il medesimo passaggio anche per la prima faccia inferiore.
* Selezionare il bordo inferiore delle facce a partire dalla prima: Edit Poly -> Border
* Deselezionare gli spigoli più interni delle facce che si sono venute a creare con il comando Bridge
* Selezionare il comando Bridge. in modo da chiudere tutti gli altri "fori". Dal menù Edit Poly selezioniamo Faces: si evidenzieranno automaticamente le facce che si sono create con il comando Bridge.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura6.JPG)

Dal menù Edit Poly selezioniamo Element (cubetto) e con Ctrl attivo selezioniamo l'oggetto. Clicchiamo poi sul comando Flip.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura7.JPG)

Dal menù Edit Poly selezionare Faces. menù Modify Selection e selezioniamo Step Mode: sulla schermata di lavoro apparirà la scritta "Step Mode: On". A partire dalla cima della molla si seleziona la seconda faccia della seconda riga.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura8.JPG)

Ripetere, con Ctrl attivo, lo stesso per la faccia speculare inferiore.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura9.JPG)

Dal menù di Edit Poly si seleziona il comando Bevel, nello specifico il rettangolino alla sua destra che ci permetterà di modificare importanti parametri. Per esempio, nella prima icona indicare "Local Normal": le altre due icone a piacimento.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura10.JPG)

Dal menù Edit Poly selezionare Border. Selezioniamo il bordo superiore e con il comando Allign facciamo in modo che i bordi siano allineati lungo l'asse z.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura11.JPG)

Selezionare i vertici superiori della molla e, con il comando Cap Holes, si chiude la figura generando una nuova faccia, che ci servirà modellare la parte superiore della vite. Stessa cosa si fa anche nella parte inferiore.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura12.JPG)

dal menù Edit Poly si seleziona Faces: si clicca sulla faccia superiore della molla. Con il comando Extrude si estrude la faccia selezionata, generando un secondo blocco non troppo alto

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura13.JPG)

Dal menù Edit Poly si seleziona Vertex: si evidenziano i vertici superiori di questa nuovo solido. Li modifichiamo con il comando Scale in modo da ottenere un prisma a base esagonale rovesciato (la base maggiore deve essere quella superiore).

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura14.JPG)

da questo nuovo solido ne creiamo un altro, con lo stesso procedimento. L'altezza di quest'ultimo deve essere molto più grande del precedente
generiamo l'ultimo solido, il quarto con lo stesso metodo.
Scaliamo di nuovo, in modo che la base maggiore del prisma sia molto più grande di quella minore.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura15.JPG)

Dal menù Edit Poly selezioniamo Faces: clicchiamo sulla faccia superiore di questo nuovo solido e, con il comando Inset, generiamo una seconda faccia esagonale che avrà lo stesso centro della più grande.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura16.JPG)

Con il comando Extrude estrudiamo la faccia in modo da generare il foro esagonale.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura17.JPG)

Dal menù Edit Poly si seleziona Edges. Si evidenziano i lati che compongono il foro esagonale. Dal menù Edit Edges (casella a destra) si modifica il valore Crease da 0 a 1,0.

A questo punto possiamo applicare il Turbosmooth, con una iterazione pari a 2.

![](https://github.com/chricassani/labmod17_ex2/blob/master/img/ref/Vite%20104321/Cattura18.JPG)

