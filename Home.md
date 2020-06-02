# Welcome to the PokeWeb wiki!

## Description
This is a test pokemon web-page that was made for an interview test. This is the front-end repo, for the backend repo just click this [link](https://github.com/JuanOrtega10/pokeAPI)

## Deployment
The next picture shows an example of a deployment of PokeWeb:
![deploy](https://user-images.githubusercontent.com/34458848/83499397-ec934680-a482-11ea-9a81-4986a8e0b0ff.png)

## Strategies
To improve the performance of my own API working in the backend, a caching strategy was used. In this case, I used Redis to store the callbacks from PokeApi in memory using key-value pairs. If there is a second call from PokeWeb for the same resource, I retrieve the stored value instead of calling the fetch function again!