# Competition Platform

A simple web app for running competitions and hackathons. Students can submit project files, judges can review and score them, and schools can create new competitions. It also includes a live leaderboard showing the top-ranked projects.

The backend is written in Python using Flask in [`app.py`](app.py), page layouts are stored in [`templates/`](templates/), and styles are in [`static/`](static/).

## Interesting Techniques

* **Centering the login page without JavaScript**: The CSS uses the [CSS `:has()` selector](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) (`body:has(.login-box)`) to automatically center the login box on the screen, without needing extra classes or JavaScript.
* **Clean table numbers**: The leaderboard uses [`font-variant-numeric: tabular-nums`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric) so numbers take up equal width. This stops columns from shifting as scores change.
* **Direct file button styling**: File upload buttons are styled directly using the [`::file-selector-button`](https://developer.mozilla.org/en-US/docs/Web/CSS/::file-selector-button) selector, so there is no need to build custom file-picker widgets.
* **Color variables**: Colors, borders, and spacing are stored in [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) (`--primary`, `--border`), making it easy to update the theme in one place.
* **Uniform form spacing**: Forms use [CSS flex gap](https://developer.mozilla.org/en-US/docs/Web/CSS/gap) to keep inputs evenly spaced without extra margins or line breaks.
* **Built-in dropdown arrows**: Dropdowns use a tiny SVG arrow embedded with a [Data URL](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs), so the browser doesn't have to download an extra image icon file.
* **Temporary storage on Vercel**: Vercel only allows saving files into a `/tmp` folder. The code in [`app.py`](app.py) checks if it is running on Vercel and puts the database and uploaded files in `/tmp` automatically so it doesn't crash.

## Useful Tools & Details

* **`sqlite3.Row`**: Lets Python read database results using column names (like `row["title"]`) instead of index numbers (like `row[0]`), without needing a heavy database library.
* **`@vercel/python`**: The runner configured in [`vercel.json`](vercel.json) that allows Vercel to host the Flask app online without managing a server.
* **Automatic database setup**: The app runs `init_db()` as soon as [`app.py`](app.py) loads, making sure database tables exist before the first user request arrives.

## External Libraries & Fonts

* **[Flask](https://flask.palletsprojects.com/)**: The Python web framework handling routes and requests.
* **[Gunicorn](https://gunicorn.org/)**: The production server listed in [`requirements.txt`](requirements.txt).
* **[@vercel/python](https://vercel.com/docs/runtimes#official-runtimes/python)**: The package used to run Python on Vercel.
* **[Inter font](https://fonts.google.com/specimen/Inter)**: The clean font loaded from Google Fonts.

## Project Structure

```
.
├── .gitignore
├── app.py
├── requirements.txt
├── vercel.json
├── static/
├── templates/
└── uploads/
```

* [`static/`](static/): Contains [`static/style.css`](static/style.css), which styles all pages, forms, and tables.
* [`templates/`](templates/): Contains the HTML templates for the login screen, dashboards, and leaderboard.
* [`uploads/`](uploads/): The local folder where student project submissions are saved when running the project on your computer.
