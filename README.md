# RRCollectionMakerCategoryUpdateTweak
This is a guide to my tweak for the RetroRewind (Auto) Collection Maker - Tool mod on Nexusmods. Not the nicest, not using "best practices" but it's working
For this tweak we are going to need the index.html file from the "Templates" folder and the app.py file from the root folder.

I do not own this tool, I just tweaked it to have a feature that I needed. Thanks for the tool for MightyX3N on Nexusmods.
Optionally, if you don't need the category update option in the UI you can just change the category in cache/collection.json.

DISCLAIMER!

This only works whenever the movie is in the "Search result block". Meaning that if you want to change the category for "Cast Away" for example, you will have to search for it first if it's not already in the results (like seen on this image)
<img width="3440" height="1310" alt="image" src="https://github.com/user-attachments/assets/93993106-7479-4d92-8cb7-82379ddd81b5" />


App.py changes: <br>
<img width="865" height="764" alt="image" src="https://github.com/user-attachments/assets/462e1ce2-669f-4293-8554-df97e2869521" />

This makes it possible to send to the Adult and Xmas categories as well:
```
    "Adult": "Adult",
    "Xmas": "Xmas",
```

Index.html changes: <br>
<img width="1411" height="1148" alt="image" src="https://github.com/user-attachments/assets/60b04a3d-51eb-4c3a-b64c-a14c26c99eac" />
This adds the dropdown (Family sends to Kid, Crime sends to Police):
```
    <form>
		  <select name="categoryUpdater" id="categoryUpdater-${esc(item.id)}">
			<option value=""></option>
			<option value="Action">Action</option>
			<option value="Adult">Adult</option>
			<option value="Comedy">Comedy</option>
			<option value="Drama">Drama</option>
			<option value="Fantasy">Fantasy</option>
			<option value="Horror">Horror</option>
			<option value="Family">Family</option>
			<option value="Crime">Crime</option>
			<option value="Romance">Romance</option>
			<option value="Sci-Fi">Sci-Fi</option>
			<option value="Western">Western</option>
			<option value="Xmas">Xmas</option>
		  </select>		  
		</form>
```
This adds the update button:
```
<button class="drawer-rm" onclick="updateGenre('${esc(item.id)}')">Update Genre</button>
```

This updates the category in your collection:
```
function updateGenre(id) {
	idSelector = "categoryUpdater-" + id;
	const dropdown = document.getElementById(idSelector);
	item = results.find(r=>r.id===id);
	item.genre = dropdown.value;
	serverUpdateGenre(id, item)
}
```

Optional: This copies the title to your clipboard whenever you click on it:
```
onclick="copyTitleToClipboard('${esc(item.title)}')"
```
```
function copyTitleToClipboard(title) {
	navigator.clipboard.writeText(title);
}
```
