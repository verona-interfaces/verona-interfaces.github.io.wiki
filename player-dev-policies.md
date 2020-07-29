# IQB-Grundsätze zur Player-Programmierung
Die folgenden Grundsätze bestimmen aktuell die Entwicklung von Verona-Playern am IQB. Sie sind nicht mit anderen Partnern bzw. Institutionen abgestimmt. Die Grundsätze sind teilweise noch nicht umgesetzt, sondern werden bei künftigen Änderungen implementiert.

## Datenformat der Unit-Definition
Aus der Unit-Definition müssen Anwendungen erkennen, welcher Player benutzt werden soll, um die Unit anzuzeigen bzw. auszuführen. Das IQB hinterlegt hier nicht eine ID eines Players, sondern benennt das Datenformat. Dies ist universeller, denn es mag verschiedene Player geben, die das Datenformat unterstützen. Außerdem ergibt sich daraus auch der notwendige Editor bzw. die Liste der möglichen Editoren für die Änderung der Unit-Defintion.

Das Datenformat besteht aus einer ID und einer Version nach Semantic Versioning 2.0.0, getrennt durch Leerzeichen. Beispiel: `iqb-dan 3.2.3`. Es werden Player bzw. andere Programmierungen als kompatibel angesehen, die mindestens diese Version unterstützen sowie maximal die letzte Version des major-Elementes der Version. Für das Beispiel würde das bedeuten, dass ein Player mit dokumentiertem Datenformat `iqb-dan 3.4.0` oder `iqb-dan 3.34.7` als zulässig angesehen wird, aber die Versionen `iqb-dan 3.2.1` sowie `iqb-dan 4.0.0` nicht.

## Player-Registry
Für Player und andere Module sollten Metadaten hinterlegt werden, die die Eignung für bestimmte Use Cases und Datenformate anzeigen und die Auswahl durch eine Anwendung unterstützen. Wir stellen uns einen Server vor, über dessen API Anfragen gestellt und Referenzen auf Player zurückgegeben werden können. Diese Referenzen sollten vorzugsweise DOI-Kennungen sein, die dann auf GitHub-Dateien aufgelöst werden.

Dieses Verfahren ist in Vorbereitung, wird aber aktuell als übertrieben angesehen angesichts der geringen Anzahl der Player. Wer Anwendungen für Verona-Plugins erstellt, sollte ein manuelles Einspielen der erforderlichen Player/Editoren usw. vorsehen.

## Kleine fokussierte Player
Das IQB wird für verschiedene Studien bzw. Befragungen unterschiedliche Player einsetzen. Man könnte Player konzipieren, die alle möglichen Interaktionselemente abdecken, das IQB möchte aber eher typische Interaktionselemente als Basisausstattung umsetzen und dann zusätzliche Player bereitstellen, die spezielle Interaktionselemente implementieren. Wir möchten z. B. eine GeoGebra-Implementation nicht auch bei Sprachtests laden oder Formate zur Kommasetzung in Mathematik-Tests bereitstellen. Wo dann genau die Grenze zu ziehen ist wird sich zeigen, aber tendenziell möchten wir kleine fokussierte Player bereitstellen.