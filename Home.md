Welcome to the git.props.mngr wiki!

#### Appendix: wbm_ref items types description
```
    Element consists from three main groups of items:
     ?E - 	items in Editor (View, Insert, Modify)
     ?F - 	items in Finder (Spreadsheet)
     ?A - 	other items - Attributes from database IGNORE
     Note: "?" means any character.

    Each main group contains several items:
     F? = 	Field in Editor/Finder/other Attribute
     R? = 	Relation in Editor/Finder
     D? = 	Domain Name in Editor/Finder/other Attribute - IGNORE
     V? = 	Value in Editor/Finder/other Attribute - second field (IGNORE others)
     I? = 	Interval in Editor/Finder/other Attribute - IGNORE
     U? =    ???? - IGNORE

    Other items in Editor:
     TE = 	Tab
     BE = 	Border Name (start)
     bE = 	Border Name (end) - IGNORE
     RE = 	Radio button (start)
     rE = 	Radio button (end) - IGNORE
     CE = 	Check box Name
     or CE = 	Radio Button (for the CE items between "RE" and "rE" items) - CHECK GUI for RB

    Note: Editor represents a window which is opened when the View, Insert or Modify is clicked.
          Finder represents a Element's spreadsheet.
          Most Iskratel's software applications are capable of generating wbm_ref file.

    Note: Context supported features (related to wbm_ref) excluded from public setup.
```