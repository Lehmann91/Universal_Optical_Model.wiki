Ergebnisse und Beobachtungen während Promotion

Metrik:
	1. Numerisch 
	2. Optisch 
	3. Anwendung

* PSF-Messungen bei Trioptics
    * Automotive-Objektive 
    * KOWA
    * Kamera kalibriert (mit Unterlegscheiben für Defokus-Einstellungen)
    * Zusätzlich: MTF, Distortion, chromatische Aberrationen 
* Aachen
    * Integration in VeroSIM besprochen und erste Integrationen erprobt
    * Messfahrt unter Defokus, Fluchtpunkt-Abschätzungen
* Valeo
* TASS
* AutoSense
* GTC
* Paper (JEI, OE)

* TF-Implementierungen
    * C++-Ansatz (HW-Ausnutzung)
    * Python
    * Python mit CUDA bei Grid-Karten

* NN
    * Zunächst reduzierte Auflösung (13x13), dann 21x21 bis final 42x42 (Downsampling zu 21x21 aus physikalischen Überlegungen) -> Bleibt es hierbei auch final?
    * Getestete Strukturen:
        * Linear
            * 1 hidden, alles Dense Layers
        * DeConv
            * 1 und 2 hidden
        * locallyConnected 1D
            * 1 und 2 hidden, locally Connected, z.T. mit Average Pooling, Dropout
        * LocallyConnected 2D
            * 1 und 2 hidden, locally Connected 2D, z.T mit Average und Dropout
        * Zernike nicht final erprobt
        * Bislang alles Vektorisiert im In-/Output, z.T. intern 2D, dann flattening
    * Metriken
        * MSE, MSLogE, SSIM, Frobenius
        * MSE und MSLogE fast identisch durch Lernverfahren
        * SSIM bis zuletzt kein deutlicher Vorteil, scheint instabil
        * Frobenius Norm aus Differenz
        * AreaMSE
        * MSE liefert bisher stabile Konvergenz 
        * CDP erprobt
    * Lernerfahren
        * ADAM bisher ausreichend stabil, Gradientenabstieg gleichmäßig, daher nicht gewechselt
    * Layergrößen
        * Halbe Output-Größe scheint vorläufig optimal, Tests laufen noch 
    * Bias
        * Hidden aktiv, output inaktiv ist ideal
    * Callbacks
        * Lernschritte werden dynamisch angepasst -> Stabilisiert Konvergenz
        * Ab einer zu geringen Änderungen wird das Training beendet, um Überanpassung zu vermeiden
    * Lernschrittanzahl
        * Durch Callback weniger relevant. Teilweise 10M Schritte erforderlich 
        * Früher maximal bis 20k
    * Seed
        * Keinen signifikanten Einfluss -> Konvergenz ist stabil -> globales Minimum 
    * Batch-Size
        * 256 als bisherige Arbeitsgröße 

* Python-Projekt
    * GUI
    * Multiplattform
    * Doku
    * Repo
    * CLI

* Vergleich und Bewertung der Ergebnisse
    * Meist einfacher Abgleich der PSF
    * Später MTF-Berechnung aus Datensatz-PSF und Model-PSF
    * Extrapolation verläuft gleichmäßig, daher bislang plausibel, keine MTF-Studie dazu bisher

* Anwendung der Ergebnisse
    * Bei Valeo-Projekt erfolgreich (mit Rotationssymmetrie)
    * Abgleich der MTF-Messungen fehlte, da Auswerteverfahren nicht offen war

* Extrapolation bei nicht vollständigem Azimuth schlagen fehl
    * Abspaltung in 15°-Schritten funktioniert gut
    * Lücken bei den Datensätzen schlagen fehl
