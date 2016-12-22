# How to modify CSV files to be imported in the database

### TIP: use LibreOffice

***
1. Remove `,`. e.g. 48.8625627018, 2.33644336205 becomes 48.8625627018 2.33644336205
2. Prepend by `POINT(` and append by `)`. e.g. 48.8625627018 2.33644336205 becomes POINT(48.8625627018 2.33644336205)
3. Replace `{"type": "Polygon", "coordinates": [[[` by `POLYGON((`
4. Replace `]]]}` by `))`
5. Replace `] [` by `, `