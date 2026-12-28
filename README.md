# e46-gast

Webseite für Mitfahrer: QR-Code im Auto scannen, Lied suchen, wünschen. Ohne App und mit dem eigenen Internet.

Die Seite allein kann nichts, der Schlüssel dazu steht im QR-Code. Er wechselt bei jedem Einschalten.

Browser und Handy im Auto treffen sich bei einem offenen MQTT-Vermittler (EMQX, ersatzweise HiveMQ). Titel, Namen und Wünsche sind dabei Ende zu Ende mit AES-GCM verschlüsselt. Der Schlüssel steht im Link hinter dem `#`, und diesen Teil schickt der Browser an niemanden.
