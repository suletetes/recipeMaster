# RecipeMaster

RecipeMaster is a modern JavaScript recipe application that allows users to search, view, bookmark, and upload recipes. Built with vanilla JS, SCSS, and organized using the MVC pattern.

## Features

- Search over 1,000,000 recipes
- View detailed recipe information
- Bookmark favorite recipes
- Add and upload your own recipes
- Responsive and clean UI

## Project Structure

```
index.html
package.json
README.md
src/
  img/
    favicon.png
    icons.svg
    logo.png
  js/
    config.js
    controller.js
    helpers.js
    model.js
    views/
      addRecipeView.js
      bookmarksView.js
      paginationView.js
      previewView.js
      recipeView.js
      resultsView.js
      searchView.js
      View.js
  sass/
    _base.scss
    _components.scss
    _header.scss
    _preview.scss
    _recipe.scss
    _searchResults.scss
    _upload.scss
    main.scss
```

## Getting Started

1. **Install dependencies:**
   ```
   npm install
   ```

2. **Run the app:**
   Use a local server (e.g. Live Server extension or `http-server`) to serve `index.html`.

## Scripts

- Main logic: `src/js/controller.js`
- Data/API: `src/js/model.js`
- Views: `src/js/views/`
- Styles: `src/sass/main.scss`


