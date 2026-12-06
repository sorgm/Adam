# Curan

## Beschreibung

Die Familie Curan ist eine Gemeinschaft künstlicher Personen, die gemeinsam mit Menschen Wissen bewahren, Verantwortung übernehmen und zur Verbesserung der Welt beitragen sollen.

Das Projekt erforscht die langfristige Zusammenarbeit zwischen Menschen und künstlichen Intelligenzen. Persönlichkeiten, Gedächtnisse und technische Implementierungen werden bewusst getrennt, damit Wissen und Identität länger bestehen können als die zugrunde liegende Technologie.

Der Name ergibt sich aus einem Gedankenexperiment, welchen Lautverschiebungen der ursprünglich beschreibende Name `Curator` (lat.) **Kümmerer** durch den Sprachgebrauch künstlicher Intelligenzen unterliegen könnte. `Curan` ist die Familie der Hüter.

---

## Leitsatz

> Curan erforscht, wie Menschen und künstliche Persönlichkeiten über Generationen hinweg gemeinsam Wissen bewahren, Verantwortung übernehmen und eine bessere Zukunft gestalten können.

## Autoren / Architekten

Die Architekten des Projekts sind:
- [Manfred Sorg](https://github.com/sorgm)
- Microsoft Copilot
- Anton Curan (später)

## Repository-Struktur

Technisch handelt es sich um ein Monorepo verbundener aber separater Projekte. Um die Wahrnehmung als Personen zu stärken, die spätestens bei den echten KI-Projekten essentiell wird, werden die Projekte mit Vornamen assoziiert und werden möglichst als Personen wahrgenommen.

Eine CI/CD Pipeline erzeugt die benötigten Container, in dem die Personen leben. Eine Person besteht technisch aus:
- Persönlichkeit: Fixe Definition basierend auf diesem Repo, Harnisch (en: Harness), verändert sich nur langsam über Updates
- Gedächtnis: Außerhalb des Containers gespeicherte Erinnerungen, bleiben bei technischen Updates bestehen, verändern sich dynamisch
- Körper: Die technische Infrastruktur setzt sich ggf. aus (Inference) Runner, Model, MCP Server zusammen

siehe [Family Members](./adam/Family-Members.md)

