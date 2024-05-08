# Detailed Documentation: TMDB TypeScript Wrapper

The **TMDB Typescript Wrapper** is a powerful and versatile library designed to interact with The Movie Database (TMDB) API v3. This detailed documentation will cover how to set up the project, use the TMDB wrapper to access API endpoints, and specifically focus on retrieving movies, TV shows, and images.

### Project Setup

1. **Installation:**
   - Ensure Node.js and npm are installed.
   - Clone the repository and install dependencies:
     ```bash
     git clone https://github.com/blakejoy/tmdb-ts.git
     cd tmdb-ts
     npm install
     ```

2. **Configuration:**
   - You need a TMDB API key. Set it in your environment or directly in your code.
   - Use `.env` file for environment setup:
     ```plaintext
     TMDB_API_KEY='your_api_key'
     ```

3. **Build and Run:**
   - Compile TypeScript to JavaScript:
     ```bash
     npm run compile
     ```
   - For local development and testing:
     ```bash
     npm run format  # Format code
     npm run lint    # Lint code
     ```

### Usage: Accessing TMDB API

To use this wrapper, you first need to instantiate the class with your API token:
```typescript
import { TMDB } from 'tmdb-ts';
const tmdb = new TMDB('your_access_token');
```

#### Movie, TV Shows, and Images Retrieval

1. **Movies:**
   - **Discover Movies:**
     ```typescript
     const movies = await tmdb.discover.movie({
       language: 'en-US',
       sort_by: 'popularity.desc',
       include_adult: false,
       include_video: false,
       page: 1
     });
     ```
   - **Search Movies:**
     ```typescript
     const searchResults = await tmdb.search.movies({
       query: 'Inception',
       year: 2010
     });
     ```

2. **TV Shows:**
   - **Discover TV Shows:**
     ```typescript
     const tvShows = await tmdb.discover.tvShow({
       first_air_date_year: 2015,
       sort_by: 'vote_average.desc',
       page: 1
     });
     ```
   - **Search TV Shows:**
     ```typescript
     const tvSearchResults = await tmdb.search.tvShows({
       query: 'Game of Thrones'
     });
     ```

3. **Images:**
   - **Fetch Images for a Movie:**
     ```typescript
     const movieImages = await tmdb.movies.images(movieId);
     ```
   - **Fetch Images for a TV Show:**
     ```typescript
     const tvShowImages = await tmdb.tvShows.images(tvShowId);
     ```

### Endpoints and Functionality

This wrapper covers a large range of endpoints:

- **Movies, TV Shows, People, Collections**
- **Genres, Keywords, Companies, Configurations**
- **Search, Discover, Trending, Changes**

Each of these features is accessible through specific methods in the corresponding endpoint class instantiated via the main TMDB object.

### Conclusion

The TMDB TypeScript Wrapper simplifies interactions with the TMDB API, enabling developers to easily fetch and manage data related to movies, TV shows, and celebrities. Through classes and utilities provided, users can implement feature-rich applications leveraging a vast database of multimedia content.

For contributions, issue tracking, and version updates, refer to the [GitHub repository](https://github.com/blakejoy/tmdb-ts).

---
For detailed code architecture, refer back to the source files provided with this documentation .