# Reel Report

Statistics and patterns from your IMDb ratings, with separate views for films and TV: genres, directors, actors, franchises, studios, creators, networks, likes and dislikes, and how your scores compare with IMDb's averages. It also gives you a film or TV persona, a nickname based on your 9s and 10s, with a story-sized share card you can download or post.

Add a friend's export to compare the two: a taste match, what each of you liked more, and what only one of you has rated. A comparison card shows both personas, each person's picks for the other, and where you split.

Export your ratings from IMDb (Your ratings → ⋯ → Export), then drop the CSV on the page. The file is read in your browser and never uploaded. Actors, franchises, studios, creators and networks are looked up on [TMDB](https://www.themoviedb.org/) through a small Cloudflare Worker in `proxy/`, which holds the API key as a secret. Only IMDb title IDs are sent.

This product uses the TMDB API but is not endorsed or certified by TMDB. Not affiliated with IMDb.
