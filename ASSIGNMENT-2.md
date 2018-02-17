## Part – 1
## News App
This is a news application which makes asynchronous calls to the BBC News API and displays the required content.
Once they enter the application, the user can either login or register
The login page:

![login](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/login.png)

Registration Page:

![reg](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/reg.png)

Once, user logins in where user enter his topic (e.g. Bitcoin) and the source from which he wants to get the news (e.g. BBC)
![news](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/news1.png)
He can enter either Topic to search, Source from which he wants or both and once he clicks on Search, respective news is shown below

He enters trump and hit on Search button.
![trump](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/trump-search.png)

If he enters trump in topic and bbc-news in source, he gets different results.

![trump_bbc](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/tru_bbc_search.png)

Below is the code for calling the BBC API
![bbc-call](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/bbc-call.png)

And the extracted results are shown using the jquery Datatables.
![datatable](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/datatable.png)

## Part – 2
## Tic-Tac-Toe
This is a game where two players play against a 3x3 matrix. Each player marks their x in a cell.
This is the main page where a 3x3 matrix is shown. 

![hoe](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/tic-home.png)

Player one puts O in the cell and Player two puts X in the cell.

![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/player-enter.png) 
When a player makes 3 in a row, the player wins the game
![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/won.png)

Once, he clicks on reset button, game starts again. Below is the code for resting the game:

![](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab2/reset.png)


## References
* Bootstrap: https://www.w3schools.com/bootstrap/default.asp
* jQuery: https://www.w3schools.com/jquery/default.asp