<h1> Chaotic TCG Online</h1> <hr>
<h2> <strong> 1. Introduction </strong> </h2> 

<i> <b> 1.1 Purpose </b> </i>
<p>   

This program is a C++ application that heavily uses the Simple and Fast Multimedia Library (SFML) to allow users to play [Chaotic TCG](https://en.wikipedia.org/wiki/Chaotic_Trading_Card_Game) on an application.
</p>

Chaotic is an American animated [science fantasy](https://en.wikipedia.org/wiki/Science_fantasy) television series produced by [4Kids Entertainment](https://en.wikipedia.org/wiki/4Kids_Entertainment). It was animated by Canadian studio [Bardel Entertainment](https://en.wikipedia.org/wiki/Bardel_Entertainment) for season 1 and South Korean studio [Dong Woo Animation](https://en.wikipedia.org/wiki/Dong_Woo_Animation) for season 2 and 3. It is based on the Danish [trading card game of the same name](https://en.wikipedia.org/wiki/Chaotic), with most of the plot based on the original storyline of the Danish trading card game. 

This wiki will serve two purposes:
* <p> <i>Development & Structure:</i> Documenting the development process and structure of the allplication.<small> </p>
* <p> <i>Instructions on Use:</i> Listing how to utilize the finished product. (POTENTIALLY)<small> </p>
  

<i> <b> 1.2 Scope </b> </i>
<p>This application will contain all game logic and systems having: Deck Building, Player vs Computer, and eventually Player vs Player implementations with internet conectivity through a player hosting matches to invite another player to.</p>


<i> <b> 1.3 Definitions </b> </i>  
<p> Screen name - The name a user will be displayed as in game </p>
<p> Player - a user to play the game </p>
<p> Creature - A card type consisting of Overworlder, Underworlder, Mepedian, Danian, and M'arillion  </p>
<p> Battle - Where two creatures ajacent to eachother on the field can attack.</p>
<p> Mugic - Cards that are themed after magic and music, thus mugic </p>
<p> Equipment - Cards you attach to your creatures to give bonuses or play towards strategies </p>
<p> Location - Where each battle between creatures can take place every turn</p>
<p> Attacks - The cards drawn and used for attacking during a battle</p>
<p> Deck - where the cards used for attacking, mugic, creatures, locations, and equipment will reside.</p>
<p> Match - The interaction between two players competing using their own decks</p>

<hr> <h2> <strong> 2. Description </strong> </h2>

<i> <b> Components </b> </i> 
<p>
There will be four main components for this application. First will be the account registration and database for those credentials. Second will be the creation of decks following the rules of Chaotic TCG based on the entire list of cards avaialabe. Third will be the ability to utilize these decks in a match against an opponent and implementing the game logic. Fourth will be a type of profile that users can access for screen name, win/loss counts and potentially stat calculation in future implementations.
</p>

<hr> <h2> <strong> 3. Requirements </strong> </h2>

<b> <i> 3.1 UI Requirements </i> </b>  
<p> UI Requirements: Login screen, Home Page/Main Menu, Deck Builder, Deck Selection to join/host, Profile, In-Game Battlefield </p>
 
<p><b> ID: UIR1 Login screen </b> 

* <p> <i>Description</i>: The user is prompted with a signup/login page where they can submit login information such as screen name, passcode, and potentially email to either register or login.<small> </p>

* <p><i>Rationale</i>: Registers/Login the user to be able to play in the application under their screen name</p>

* <p><i>Dependency</i>: N/A

<p><b>ID: UIR2 Home Page/Main Menu</b>

* <p><i>Description</i>: This is the main page that displays the options of "Deck Builder", "Profile", "Choose Deck to Host/Join".</p>

* <p><i>Rationale</i>: Users can view and access different menues from this hub </p>

* <p><i>Dependancy</i>: UIR1, UIR3, UIR4, UIR5 </p>


<p><b>ID: UIR3 Deck Builder</b>

* <p><i>Description</i>: Here the user will be able to craft and save decks to be used in a match.</p>

* <p><i>Rationale</i>: This will allow for players to create and save decks to choose from when hosting a match</p>

* <p><i>Dependency</i>: UIR2 </p></p>


<p><b>ID: UIR4 Deck Selection </b>

* <p><i>Description</i>: This screen will display all decks created and allow selection to begin the hosting/joining process.</p>

* <p><i>Rationale</i>: Users can choose decks created and saved, then either host a game under a specific code or join utilizing the code of a player who is hosting </p>

* <p><i>Dependancy</i>: UIR2 </p>
</p>	
	

<p><b>ID: UIR5 Profile Page</b>

* <p><i>Description</i>: View your current profile, change screen name, and view win/loss ratio</p>

* <p><i>Rationale</i>: For the user to view their account and edit their screen name. </p>

* <p><i>Dependency</i>: UIR2</p>

</p>

<p><b>ID: UIR6 In-Game Battlefield</b>

* <p><i>Description</i>: Where you play Chaotic TCG against an opponent</p>

* <p><i>Rationale</i>: Where the game logic displays to the user for play </p>

* <p><i>Dependency</i>: UIR4</p>

</p>


<i> <b> 3.2 Functional Requirements </b> </i>

<p><b> ID: FR1 </b></p>
 
<b> Player Database </b>  
* <i> Description </i>: The database stores information on player authentification and is checked when a user logs in or creates an account, if the screen name is already taken users will get an error
* <p><i> Dependencies</i>: TBD </p>

 <p> <b> ID: FR2 </b> </p> 
<b> Deck Database </b>

* <i> Description </i>: The database stores data pertaining to decks the user creates and that can be selected from to play with

* <i>Dependencies </i>: TBD   


<p><b> ID: FR5 </b></p>
<b> Game Logic </b> 

* <i> Description </i> : Implementation of Chaotic TCG rules and gameplay for the battlefield UI requirement </small> 

* <i> Dependencies </i>: TBD

<p><b> ID: FR6 </b></p>
<b> Host/Join connectivity </b> 

* <i> Description </i> : Creating internetworking between two players by having the hosting player open a port for the joining player to connect to their game instance</small> 

* <i> Dependencies </i>: TBD 


<i> <b> 3.3 Non-Functional Requirements </b> </i>

<p><b> ID: NFR1 </b></p> 
<b> Screen Settings </b>

* <i> Description </i>: Having varying set resolutions for the application to display in 

* <i> Rationale </i>: The size of window will have various pre-determined resolution settings  

<p><b> ID: NFR2 </b></p> 
<b> Account Security </b> 

* <i> Description </i>: Passwords and accounts must be stored and recalled in a safe, secure manner

* <i> Rationale </i>: If the account is not safe then player credentials can be comprimised

<p><b> ID: NFR 3 </b></p> 
<b> Network connectivity </b> 

* <i> Description </i>: Creating a pipeline/route that connects the players to one another.

* <i> Rationale </i>:  If there is no efficient connection between the two there is no way to play against others


<hr> <h2> <strong> 4. Prioritization </strong> </h2> 

<table>
  <tr>
    <th> Order </th>
    <th> Task </th>
    <th> How to Perform Task </th>
  </tr>

  <tr>
    <td> 1. </td>
    <td>Create UI elements to allow for user authentication </td>
    <td> -Learn SFML to create windows and text input bars for typing within window for gather user authentication </td>
  </tr>

  <tr>
     <td> 2. </td>
     <td>Create secure storage for user credentials</td>
     <td> -Learn different encrypted/protected methods of storing/requesting the user credentials and allow for account creation and login  </td>
  </tr>

  <tr>
     <td> 3. </td>
     <td>Create UI for Main Menu</td>
     <td> -Learn SFML to create menu buttons that can be clicked and direct the user to new menus </td>
  </tr>
     
  <tr>
     <td> 4. </td>
     <td>Create Deck database and UI </td>
     <td> -Utilize SFML to create display for all cards sorted by types </td>
  </tr>

  <tr>
     <td> 5. </td>
     <td>Implement Deck Creation UI</td>
     <td> -Utilize SFML to interact with cards from the database to have them saved to a deck for future player use </td>
    
  </tr>

  <tr>
     <td> 6. </td>
     <td>Create Deck Selection UI</td>
     <td>-Implement menu, connecting to the main menu, where saved decks appear for selevtion to then begin the hosting/joining screens</td>
  </tr>

  <tr>
     <td> 7. </td>
     <td>Battlefield UI</td>
     <td>-Implement UI for cards to be seperated by proper card types for gameplay purposes</td>
  </tr>

  <tr>
     <td> 8. </td>
     <td>Gameplay Logic</td>
     <td>-Implement core game logic to be able to play once UI aspects and objects are properly added</td>
  </tr>

  <tr>
     <td> 9.</td>
     <td>Internetworking connectivity</td>
     <td>-Implement Networking capabilites for the joining/hosting process</td>
  </tr>
</table>



<hr> <h2> <strong> 5. Diagrams </strong> </h2> 

<p><b> Class Diagram </b></p> 


<p><b> Use Case Diagram  </b></p> 




![ChaoticTCG Use Case Diagram](https://github.com/AbdulazizAlSaid/ChaoticTCG/assets/90004014/94293582-bc1c-45fb-8253-5ed8dba32f40)



