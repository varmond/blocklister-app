# Blocklister

An iOS app for keeping lists of movies and TV shows, sharing them with other people, and tracking what you've watched.

| Home | List | Movie details | Episode tracking |
|---|---|---|---|
| ![Home screen with three lists](screenshots/home.jpg) | ![A list with watched movies at the bottom](screenshots/list.jpg) | ![Movie details with rating and cast](screenshots/detail.jpg) | ![TV episodes with watched ones checked](screenshots/episodes.jpg) |

## What it does

- Lists of movies and shows, with watched items kept in their own section
- Shared lists that collaborators can add to, with a feed of recent activity
- TV progress tracked episode by episode, with an "up next" episode
- Ratings and reviews
- Search across movies, TV and people, with cast, images and where to watch
- Email accounts with sign-up, password reset and email change
- iPhone and iPad layouts using iOS 26 Liquid Glass

## How it's built

- Swift and SwiftUI, using MVVM with `@Observable` view models
- [Supabase](https://supabase.com) for accounts and data
- [TMDB](https://www.themoviedb.org) for movie and TV information
- Separate Swift packages for sign-in rules and search
- XCTest, with fakes standing in for the network

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. Posters and images in the screenshots come from TMDB and belong to their owners. The lists shown are sample data.
