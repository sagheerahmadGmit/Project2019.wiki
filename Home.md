Welcome to the React Project 2019 Wiki!

This is a Car Dealership App. For the best results please run in Google Chrome.

This project has 6 different Pages/Components: 

1. Home Page
2. Read Page
3. Create Page
4. Edit Page
5. About Us
6. Contact Us

1) I used a Carousel from Bootstrap because I wanted a slideshow and also because it looks very nice. The picture changes every 5 seconds. All the images are also links so when they are clicked they bring the user to the Read page. I also used a navbar from Bootstrap. The navbar moves with the page. When the user scrolls down the page, the navbar stays on the screen. I kept the footer simple with a couple links and a marquee. The marquee is a scrolling piece of text.  The NavBar and Footer appear on all pages/components.

![image](https://user-images.githubusercontent.com/37177234/69907789-0371b700-13d4-11ea-9126-fe981a0530a0.png)

2) The read page pulls all the cars down from the database and displays them to the user.  I decided to go with a modal instead of a card because the modal layout looks better. I used some css to change the color of the text and change the size of the modal. I also aligned everything to the center. The edit and delete function are also on the read page. The user can delete a car object or edit the car details. If the user deletes the object It gets deleted from the server and the page. A reload method is run after the delete to make sure the page only has cars that are still on the database. When the user clicks the edit button they are taken to a different page where they are presented with the current details of the car and they ca change the current details with new ones.

![image](https://user-images.githubusercontent.com/37177234/69907827-7d09a500-13d4-11ea-94ca-c0cc472593d1.png)

4) The create page is where the user can add a new car to the database. It asks the user to input the required details about the car and submit it. The details are then saved to the server and the database.

![image](https://user-images.githubusercontent.com/37177234/69907812-4df33380-13d4-11ea-9197-371166c93690.png)

5) The About page is just a normal page with a couple reviews from previous customers and gives a small information about the car dealership. 

![image](https://user-images.githubusercontent.com/37177234/69907838-a296ae80-13d4-11ea-893f-57c137b0cc10.png)

6) The Contact us page is where users can send us any questions and queries that they might have. They enter all there details and submit the query, once they have done that, the query is saved into the server and can be accessed through localhost 4000. It is also saved in the Mongo db.

![image](https://user-images.githubusercontent.com/37177234/69907840-b6daab80-13d4-11ea-9105-73c905152bff.png)