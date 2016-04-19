Welcome to the fi-openatv wiki!


Ensimmäisenä pähkinänä tuli vastaan WLAN käyttöön otto.
Toimii kun naputtelee komentoriville "vi /etc/wpa_supplicant.conf"
ja lisää rivit:  
        ssid="oman_verkon_nimi"  
        psk="salasana"  
ja lisäksi komkento 'ifup wlan0'

Todettu, että ajurit olemassa ja sen puolesta olisi valmista.
Siellä taitaa olla joku plugin ja hommaa ei ole tarvis tehdä telnetin kautta?

Kaukosäätimen kautta homman voi myös tehdä. Menu-Asetukset-Järjestelmä-Verkko-Device Setup  

### TV:n käyttö Vu+:n kapulalla
Kapulan TV-näppäimen ohjelmointi menee ([ohje](http://www.vuplus-community.net/board/threads/howto-program-vu-universal-rc-to-control-tv.7204/)):  
Painetaan 1 ja 3 näppäimet yhtä aikaa kunnes 'TV virta' näppäin on valaistu.  
Syötetään valmistajakoodi. Esim Samsung 2448. Koodit löytyy manuaalista (esim [http://www.vuplus-community.net/board/threads/vu-user-manuals.7203/](foorumin manuaalilinkki)).  
Koodin jälkeen painetaan MUTE näppäin ja kohdistetaan kapula TV:hen kunnes TV:ssä tulee mute käyttöön.  
Lopeta muten painaminen. Tarkista äänenvoimakkuuden säätöjen toimiminen.  

Lopetus tehdään painamalla yhtä aikaa sekä OK-näppäintä että STOP (tallennuksen pysäytys). 'TV virta' sammuu.

tästä jatkuu...