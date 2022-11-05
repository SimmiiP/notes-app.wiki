## List Notes

Prints all notes. the API function fetches all notes.


## List Active Notes

Prints active notes. The API function fetches notes where the isNoteArchived
field is set to false.


## List Archived Notes 

Prints archived notes. The API function fetches notes where the isNoteArchived 
field is set to true.

## List Notes To-Do

Prints notes to-do. The API function fetches notes where the noteStatus
field is set to false.

## List Notes Done

Prints notes done. The API function fetches notes where the noteStatus
field is set to true.

## List Notes by Selected Priority

Prints notes by selected priority. The API function fetches notes that contain the same 
number between 1 and 5 as imputed by the user in the priority field.


## List Notes by Category

Prints notes by category. The API function fetches notes that contain the same words as
imputed by the user in the category field. This accounts for half imputed categories and when words 
are not fully spelled. 