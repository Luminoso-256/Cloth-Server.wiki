Setting up a Cloth server is much like setting up a normal server, but there are a couple things to keep in mind:

 - Unlike server.properties, server.gamerules is queried on the spot, meaning that a gamerule is only saved to the list when its first needed, and as such if you wish to have something a certain way from the start, add to server.gamerules ahead of time

- blocks.mappings is key to ensuring /give works. If you dont supply this file by default, Cloth will fill in any requested string to direct to id 0 [The repo has a default reccomended mapping to get you started](https://github.com/Luminoso-256/Cloth-Server/blob/main/res/blocks.mappings)

- Cloth is still in development! If you catch something fishy, feel free to report a issue.