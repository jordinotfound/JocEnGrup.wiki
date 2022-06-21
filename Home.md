Videojoc - Vladdy

El videojoc que hem desenvolupat ha estat inspirat en una pràctica de l'assignatura Disseny Conceptual dels Videojocs. El joc es basa en un joc bèl·lic el qual vam basar en l'actual guerra entre Ucraïna i Rússia. La idea principal ve donada pel fet que la pràctica a desenvolupar havia de tractar sobre un tema d'actualitat. A partir d'aqui, comencen a sorgir idees per desenvolupar el joc.

Primera fase d'idees:
En un principi sorgeix la idea de fer un joc de plataformes lineal en el qual no es pugues tornar enrere. La idea ens sembla bona però acabem optant per altres opcions. En un moment donat se'ns presenta la idea de fer un endless runner. El que ens va agradar d'aquesta idea es la facilitat de poder adaptar-la a javascript, ja que cap dels tres dominavem molt aquest àmbit.

Definició del joc:
Un cop amb la idea general comencem a pensar com podia funcionar aquest joc. Decidim fer un endless runner amb top-view i en 2d. El funcionament d'un endless runner és bàsicament anar esquivant obstacles per uns carrils i la dificultat del qual rau en augmentar la velocitat gradualment i augmentar l'aparició d'obstacles. En una fase temprana també pensem en afegir mecàniques i algunes habilitats diferents com bé podria ser ajupir-se o guanyar el doble de puntuació respectivament. A banda d'això pensem en fer diferents obstacles amb diferents mides i que puguessin restar més o menys puntuació en funció d'aquest.

Començar a implementar:
Ja definit el joc comencem la fase d'implementació. En primer lloc comencem escribint el codi html i donem estils amb css. La part més fàcil i divertida ja que no va tindre gaire complicació i vam editar els estils al nostre gust.
Vam dissenyar el logo que respresenta els tres membres del rup. Un cop dissenyat i triat el color vam fer que en passar el ratolí per sobre canvies de color a taronja. Va quedar ben guapo.

Un cop la pàgina va estar al nostre gust vam començar a implementar el codi en phaser i es aqui on van vindre els primers problemes. Per començar a implementar vam seguir les diapositives que el nostre gran professor ens va oferir al moodle. Per començar es va implementar el personatge al qual li vam donar físiques per tal que es pugues desplaçar lateralment per l'escena. En acabat vam ficar el fons perquè l'escena tingues certa coherència.

El moment de guardar partida va tindre certes complicacions. En un principi no podiem fer coincidir els elements que voliem guardar amb el lloc que es guardava. Més complicacions van arribar al moment de guardar les propies partides en l'array de partides. No va anar més enllà aquest apartat i vam aconseguir guardar partides.

En carregar la partida se'ns van presentar nous problemes ja que no aconseguiem accedir a la partida concreta. A banda d'això, els valors que es carregaven no coincidien amb aquells que guardavem en els arrays.

Un cop implementat tot això vam estar intentant balancejar la velocitat i la puntuació. Amb aquest tema també vam tindre certs problemes ja que les variables no funcionaven exactament com nosaltres voliem. Aquest problema ha persistit a la pràctica i s'ha vist reflexat en un sistema de puntuació més elevat del que nosaltres voldriem.

Comentaris:
Ens ha semblat una pràctica interessant amb la qual ens hem trobat més problemes dels que voldriem. A banda d'això ens hem vist bastant afectats per la manca de temps i per la dificultat d'un llenguatge com és javascript. També remarcar que vam trobar a faltar més ajuda d'internet per banda de phaser, ja que hi ha molt contingut que pertany a altres versions del mateix.

Cal destacar que tots els issues (o quasi bé tots) han estat tractats per el Bernat, el motiu és que tots hem treballat conjuntament, ja que compartim pis, i el codi sempre ha anat a parar a l'ordinador d'en Bernat.