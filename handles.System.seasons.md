## Description
Typen an Jahreszeiten

In this cell array all possible and hand able types of seasons are defined. This is done within the function [get_default_values_GAT](https://github.com/FXaverZ/DistributionGridAnalysisTool/blob/master/1_Program/Functions/get_default_values_GAT.m)
## Type
`[n,2] cell` 
## Format
 1. Spalte: programminterne Bezeichnung (Shorttext)
 2. Spalte: Bezeichnung für User / Ausgabe (Longtext)
## Example
    handles.System.seasons =   {... % Typen der Jahreszeiten
        'Summer', 'Summer';... 
        'Transi', 'Transition';...
        'Winter', 'Winter';...
        }; 