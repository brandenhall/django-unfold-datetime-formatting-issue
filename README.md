# Example Project for Django Unfold Issue

The issue is that RangeDateTimeFilter does not work with localized formats.

Uses [uv](https://docs.astral.sh/uv/)

To run example:
```
uv sync
uv run manage.py runserver
```

Admin is at [http://localhost:8000/admin](http://localhost:8000/admin)

Notes - 
1. Localized `formats.py` for English in `example/formats/en/formats.py`
2. This is specified in `settings.py` via `FORMAT_MODULE_PATH`
3. Username and password for Django admin is `admin`/`admin`
4. Open the Events change list and try to filter on dates, e.g. October 10-13 - filtering will not work