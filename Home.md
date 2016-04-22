Tänne kokoan Vu+ Solo SE v2:n käyttöön otossa ja käytössä vastaan tulleita asioita.

Ensimmäisenä pähkinänä tuli vastaan WLAN käyttöön otto.
Toimii kun naputtelee komentoriville "vi /etc/wpa_supplicant.conf"
ja lisää rivit:  

    ssid="oman_verkon_nimi"  
    psk="salasana"  

ja lisäksi komkento 'ifup wlan0'.

Tuon olisi voinut tehdä kaukosäätimen kautta. Polku valikkoon: Menu-Asetukset-Järjestelmä-Verkko-Device Setup  
Sinne tarvittavat tiedot lähtee toimimaan. /etc/networks tiedoston omalla säätämisellä saattaa netti pudota käytöstä... ja palautus alkaa FLASHin latauksella USB-tikulta :)



tästä jatkuu...
(toisia aiheita muilla sivuilla)