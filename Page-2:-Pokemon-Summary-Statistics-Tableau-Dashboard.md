Making a Tableau Dashboard in pretty colors with Pokemon data from an unknown source. (Thank you, whoever you are.) This data includes all Pokemon from the Red/Blue games through the X/Y games, so Bulbasaur through Zygarde.

Please see the accompanying .ipynb file in this Repo if you are interested in learning more about the cleaning I did on this data. Please forgive the appearance of the "Ã" or "Â" characters, this is a bug from hosting Jupyter Notebooks inside Git I haven't solved yet.

**Project files in this Repo:**
1. "pokemon.xlsx" - Original data - [Link!](https://github.com/danieljamesdavis/Portfolio/blob/main/pokemon.xlsx)
2. "Pokemon_Clean.xlsx" - Cleaned data - [Link!](https://github.com/danieljamesdavis/Portfolio/blob/main/Pokemon_Clean.xlsx)
3. "Pokemon Tableau.ipynb" - Summary of data cleaning - [Link!](https://github.com/danieljamesdavis/Portfolio/blob/main/PokemonTableau.ipynb)
4. The dashboard itself hosted on Tableau Public - [Link!](https://public.tableau.com/app/profile/dan.davis1789/viz/PokemonViz_16637065734140/Dashboard#1)

### **To Do List**

-Instead of having 2 entries for a pokemon, make a Type1 and Type2 column, with Type2 able to have a null value - DONE

To Dos (For me)

-Counting the number of pokemon total by type - DONE

-Average stats of each pokemon by type - DONE

-Average attack power of pokemon moves per type - DONE

-Make clicking a tooltip of a certain type trigger a filtering on a table of all the pokemon.

-Counting the number of evolutions per type

-How many evolutions change the pokemons type? (Is there a new Type1 ever, or does it only ever just add/remove a Type2?)