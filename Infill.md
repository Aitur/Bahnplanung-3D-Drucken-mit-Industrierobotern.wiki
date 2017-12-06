# Nutzen
Die Klasse Infill erlaubt das generieren mehrerer Infillmuster, für eine Default Dichte von 20% auf Grundlage eines Voxelmodells.
Dazu werden die Raumkoordinaten eines Voxels von den mit "Is_" beginnenden Methoden entgegen genommen, und gegebenen falls nach Vorbereitung, einen Wert zwischen 1 und 0 Ausgegeben
# Integration
- 
# Tests
Das Dokument [Infill_old](https://github.com/Aitur/Bahnplanung-3D-Drucken-mit-Industrierobotern/wiki/Infill_old) enthält eine Main Methode für Manuelle Tests sowie eine ältere Lösung des 3DInfills
# Methoden
## Getter & Setter
### BaseCell
-
### Density
Ein Integer bestimmt die Infilldichte in 1/Density -> Infillsatz in Prozent
### Offset
Integer Unterscheidet zwischen Varianten von Line und Line3D Infill 

## Generator
### Generate_3DInfill
Gibt eine Einzelzelle für den 3DInfill zurück, Vorbereitung für Is_3DInfill.
### Generate_HexInfill
Gibt eine Einzelzelle für den HexInfill zurück, Vorbereitung für Is_HexInfill.
## Is_
### Is_3DInfill
Bestimmt ob ein Voxel reduziert auf die Einzelzelle gesetzt wäre für einen 3D Infill.
### Is_HexInfill
bestimmt ob ein Voxel reduziert auf die Einzelzelle gesetzt wäre, für eine, aligned an der z-Achse, Plakatierung mit Honigwaben.
### Is_LineInfill
bestimmt ob ein Voxel gesetzt wäre, für eine, aligned an der z-Achse, Einteilung des Modells durch Orthogonale Linien. 
Der Offset gibt die Verschiebung vom Rand des Modells an.
### Is_Line3DInfill
bestimmt ob ein Voxel gesetzt wäre, 
Für 0ffset ist 0:
für eine Einteilung des Modells durch Orthogonale Ebenen.
Sonst:
für eine Einteilung des Modells durch vier geneigte Gruppen paralleler Ebenen durch das Modell.
