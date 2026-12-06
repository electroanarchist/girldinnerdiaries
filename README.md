# GirlDinnerDiaries, structured

## General info
A grand total of 29791 opening posts coming from /r/GirlDinnerDiaries, beginning from 2026-07-14 18:24:13 until 2026-11-03 16:11:14, which met an abrupt end because of Reddit's anti scrapping policies. **The first line of the dataset are the titles of the columns**.

## Dataset fields
- `id`: Reddit post ID
- `title`: Post title
- `body`: Full post body
- `url`: Full url
- `author`: Author username
- `created_utc`: Post's UTC timestamp
- `author_flair`: sanitised author flair
- `post_flair`: sanitised post flair

## Sanitisation
- Flairs are lowercased
- Flairs are stripped of characters other than the roman alphabet `/[^a-z0-9]/`

## Recommendations
- Filter by `body`: some posts were deleted as the bot was scrapping them, so there's some `[deleted]` posts. Also, as per my studies, posts below 150 characters are notoriously low quality.
- Take out structure using an LLM :-)

# Contact me
If you find any cool insight, contact me via Discord: `electroanarchist`

