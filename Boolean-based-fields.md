
## Archive Notes 

The user has to input the index number of the note they would like to archive
and confirm that they want to archive it in the main which reads these responses.
The answers to the questions are yes and no for the function to read, and the first letter 
of the users response has to be to uppercase. 
The API function then marks the isNoteArchived field to true instead of its default false.
The listing function for active notes is also used here to list the notes that can be archived.


## Mark a note done 

The user has to input the index number of the note they would like to mark done,
and confirm that they would like to mark it done with a yes or no answer same as the
archive notes function. The API function then marks the note status field as true.
The listing function for notes to-do is also used here to list the notes that can actually 
be marked done 


## Mark a note to-do 

Similar to the previous entry except that the functions now do the opposite, 
the listing function for notes done is used to list the notes that can be marked to-do.