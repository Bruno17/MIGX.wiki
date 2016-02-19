

Notes on the CMP-Creation with MIGxDB:

* in a custom CMP, if you want to use the trash-view (Actionbuttons -> toggletrash), make sure to use the Contextmenu: recall_remove_delete and not: remove. Also your schema needs to have a field "published" and this field has to be set up in the columns-tab (you can there hide it, but it is needed to work).

* in fact every field you want to be able to influence in your grid must be set up as a column