# Nutzen
Die Klasse Infill erlaubt das generieren mehrerer Infillmuster auf Grundlage eines Voxelmodells.
Dazu werden die Raumkoordinaten eines Voxels von den mit "Is_" beginnenden Methoden entgegen genommen, und gegebenen falls nach Vorbereitung, einen Wert zwischen 1 und 0 Ausgegeben
# Integration
Jedes Voxelmodell besitzt ein Objekt von Infill das Optional im Konstruktor definiert wird(Ansonsten ist der Infill leer)
die Methode Insert_Infill ersetzt die als Infill gekennzeichneten Voxels des Modells mit dem Angegebenen Muster.
# Tests
Im Programm gibt es die Test Methode testeMuster die eine mustererzeugung.txt mit einem 30*30*30 Muster füllt

# Methoden
##Constructor
Der Konstruktor Benötigt einen Wert für die Infill Dichte in ganzzahligen Prozent(20 für 20%)
Außerdem einen String mit dem Korrekten Namen eines Infill musters: 3DInfill, HexInfill, LineInfill, Line3DInfill.
Optional kann ein Offset gesetzt werden.
## Generator
### Generate_3DInfill
Gibt eine Einzelzelle für den 3DInfill zurück, Vorbereitung für Is_3DInfill.
### Generate_HexInfill
Gibt eine Einzelzelle für den HexInfill zurück, Vorbereitung für Is_HexInfill.
## Is_Infill
ruft die korrekt benannte der folgenden Methoden auf(stürzt im falle eines Falschen Namens ab!):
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
