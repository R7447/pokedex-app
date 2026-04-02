#Pokémon Finder Web App
A simple, clean, and responsive Pokédex web application that allows users to search for Pokémon and view their base stats.
This project utilizes the PokéAPI to fetch real-time data using modern JavaScript.

#Features
1.Pokémon Search: Search for any Pokémon by its official name.
2.Live Data Fetching: Uses the Fetch API to retrieve up-to-date data from PokéAPI.
3.Stats Display: Shows the Pokémon's sprite (image), Attack, Defense, and Speed stats.
4.Error Handling: Includes alerts for empty inputs and "Not Found" messages for invalid names.

#Built With
HTML: Markup structure.
CSS: Custom styling and layout.
JavaScript : Asynchronous programming with async/await and Fetch API.
PokéAPI: The RESTful Pokémon API.

#How it Works
The application captures the user's input, converts it to lowercase, and sends a request to the PokéAPI endpoint.
Once the data is received, it dynamically updates the result div with the Pokémon's details.

