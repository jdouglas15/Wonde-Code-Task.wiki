Welcome to the Wonde-Code-Task wiki.

Please see below for brief rundown of functionality.


API call to get all staff and showing them in a table:
<img width="1440" alt="Screenshot 2023-10-25 at 10 57 23" src="https://github.com/jdouglas15/Wonde-Code-Task/assets/32569296/217cdbc8-789d-4bbd-a1ab-a008d360f4c2">

Use the checkbox to hide staff who don't have classes:
<img width="1440" alt="Screenshot 2023-10-25 at 10 57 30" src="https://github.com/jdouglas15/Wonde-Code-Task/assets/32569296/6d675cc8-633a-4bdf-90c9-57fc636fdbbe">

Viewing classes from the staff table takes you to a basic staff page where it shows the number of classes they have and their classes in a table:
<img width="1423" alt="Screenshot 2023-10-25 at 11 00 35" src="https://github.com/jdouglas15/Wonde-Code-Task/assets/32569296/1ec384f9-f70b-41be-9876-066efe09d776">
This done by passing the staffObj Object to the child component, reducing the need for frequent API calls.

If applicable, it also shows if they have classes for the current day below this by filtering the API based off classes that are after yesterday's date and before tomorrow's date: 
<img width="1437" alt="Screenshot 2023-10-25 at 11 02 07" src="https://github.com/jdouglas15/Wonde-Code-Task/assets/32569296/813a50a5-4eb8-4c9c-900f-a45ad519552c">
This can be further advanced with a vue-datepicker or next day/prev day selector, but time didn't permit.

Finally, they can view each students within that class:
<img width="1440" alt="Screenshot 2023-10-25 at 11 03 39" src="https://github.com/jdouglas15/Wonde-Code-Task/assets/32569296/85220f6e-89be-42bb-9b48-78af26ccbadf">

Thanks,
Jonny







