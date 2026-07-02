<html>
<body>
<!--StartFragment--><html><head></head><body>&lt;!--
=====================================================================
DOKUMENTATIONSRICHTLINIE – ANLEITUNG (vor dem ersten Ausfüllen lesen)
=====================================================================

1. Kopiere diese Datei pro Funktion/Tool und benenne sie sinnvoll
   (z. B. doku_&lt;funktionsname&gt;.md).
2. Fülle den Kopfbereich (Metadaten) bei JEDER Bearbeitung aktualisiert aus.
3. ELI5 = Erklärung so einfach, dass sie auch fachfremde Kollegen verstehen.
4. Technische Erklärung = Details für Entwickler/Admins.
5. CHANGES-PRINZIP (wichtig!):
   - Änderungen werden IMMER als NEUER Block ergänzt (additiv).
   - Alte Funktionen/Implementierungen werden NICHT gelöscht,
     sondern höchstens als "veraltet"/"ersetzt durch ..." markiert.
   - Jeder Change referenziert den zugehörigen Commit und erklärt,
     WAS geändert wurde und WARUM.
6. Kommentare wie dieser (&lt;!-- ... --&gt;) sind Hinweise und können
<h1>im fertigen Dokument stehen bleiben oder entfernt werden.</h1>
<p>--&gt;</p>
<h1>Dokumentation: <code>&lt;Funktion / Tool Name&gt;</code></h1>

Feld | Wert
-- | --
Status | Entwurf / In Review / Produktiv
Version | v0.0.0
Zuerst angelegt | JJJJ-MM-TT – Name
Letzte Änderung | JJJJ-MM-TT – Name
Bearbeitet von | Name(n)


<h3>Dependencies</h3>
&lt;!-- Externe Libraries, Services, interne Module – möglichst mit Version. --&gt;
<ul>
<li><code>dependency-name</code> – <em>Zweck</em> – <code>Version</code></li>
<li>…</li>
</ul>
<h3>Benutzte Files / Code</h3>
&lt;!-- Relevante Dateien/Pfade/Module, die zu dieser Funktion gehören. --&gt;
<ul>
<li><code>pfad/zur/datei.ext</code> – <em>Rolle im Ablauf</em></li>
<li>…</li>
</ul>
<h3>Bekannte Einschränkungen / Known Issues</h3>
&lt;!-- Optional: Grenzen, Bugs, TODOs, Randfälle. --&gt;
<ul>
<li>…</li>
</ul>
<hr>
<h2>Changes</h2>
&lt;!-- ADDITIV! Neueste Änderung oben. Nichts löschen – nur ergänzen.
     Alte Einträge bleiben zur Nachvollziehbarkeit bestehen.
     Kopiere den Block unten für jede neue Änderung. --&gt;
<h3>JJJJ-MM-TT · <code>v0.0.0</code> · Commit <code>abc1234</code> · <em>Name</em></h3>
<ul>
<li><strong>Was wurde geändert:</strong> …</li>
<li><strong>Warum:</strong> …</li>
<li><strong>Betroffen:</strong> <em>(Tabellen / Funktionen / Files …)</em></li>
<li><strong>Ersetzt / veraltet:</strong> <em>(falls etwas abgelöst wurde – alte Version bleibt dokumentiert)</em></li>
</ul>
<hr>
&lt;!-- Weitere Change-Blöcke darüber einfügen (neueste oben). --&gt;</body></html><!--EndFragment-->
</body>
</html>