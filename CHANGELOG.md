# Changelog

What changed in each TacTrace release, newest first. Downloads are on the
[Releases](https://github.com/orbat-mapper/tactrace-public/releases) page.

## 1.62.0 - 2027-01-01

### New

- **Large frame text**: draws the text inside a unit's frame (AA) larger, and widens the frame to fit, so an army can read **EIGHTEENTH** as on a printed campaign map. Turn it on for a land unit with text in its frame, in the Details Panel, in **Text amplifiers**, or for several selected symbols at once, and set the size of the text with **Frame text size**. It is saved with the Map and kept in image, map sheet and KMZ exports.
- **Sea depths** on the Atlas basemap: tints the sea in slight steps below 200 m, 2,000 m and 4,000 m, as the elevation bands do the land. Turn it on under **Show** in **Atlas options** in the Basemaps panel. The tints follow your water and coast colors.
- A new example, **Philippine intelligence coverage, 1943–1945**: the guerrilla commanders' intelligence nets redrawn from General MacArthur's official reports. Each island group is a rough area that **Clip to land** ends at the coast.

### Improvements

- The **World War II Asia-Pacific**, **Sicily** and **Barbarossa** examples have a lighter sea and show its depths.
- The **Campaign in the West, 1940** example has the same muted vintage colors as the other West Point maps.
- The **Antietam**, **Asia-Pacific**, **Sicily** and **Barbarossa** examples are redrawn in those muted colors too, and the **Minard** example stands out on a gray basemap.
- The **Campaign in the West**, **Barbarossa**, **Sicily** and **Asia-Pacific** examples name their armies in wide frames, as the West Point maps do, and units that overlapped have moved apart.
- **Duplicate** in **Maps on this device** now tells you when the copy leaves out Items this version of TacTrace can't show. Before, it left them out without a word.

### Fixes

- A Map holding a control measure of a kind this version of TacTrace doesn't know now opens without it and tells you how many were left out. Before, the whole Map failed to open, or one of its pages couldn't be shown. A Map on this device that holds one isn't opened, so nothing is lost by saving over it; choose **Duplicate** in **Maps on this device** to get a copy without it.
- Dragging, drawing and reshaping work again on a Map with a visible latitude/longitude grid and grid snapping on. Before, a drag could stop with an error and leave the item where it was.

## 1.61.0 - 2026-12-30

### New

- **Clip to land**: draw a rough shape over a country or an island and have it end at the coast. Turn it on in a layer's **⋯** menu, and the basemap's own water covers what lies at sea, at every zoom. The shape itself isn't cut, so it stays easy to edit. The layer is then below all others and under the basemap's roads and labels, and it fades and changes color with the basemap. Text and symbols in it stay on top. It works on Atlas, Phosphor and most other vector basemaps; on satellite imagery the layer is drawn whole. Exported images are clipped as on the map. Transparent images, PDF and SVG map sheets, KML, KMZ and ORBAT Mapper scenarios have no water to cover the shape, so they carry it whole, and the export says so.
- A new example, **The Norse Pirates, 750–1000**: the Viking raids, settlements and portage routes redrawn from the West Point atlas. Every raiding route is a Split Arrow, and one of them branches from Norway to Ireland, Iceland, Greenland and Vinland. The settlements are rough areas that **Clip to land** ends at the coast.

### Improvements

- TacTrace remembers the MapBundles you open, as it does PMTiles archives. The one whose basemap or elevation data was in use opens again by itself when you come back, in the same style. If the browser must ask before reading the file, the basemap you had before shows until you choose **Allow access**. The others stay listed in the **Basemaps** panel, ready to open. Firefox and Safari don't keep access to files, so choose **Select file…** there. The standalone file still keeps bundles only until you reload.
- PMTiles files you drop on the map are remembered too, and refusing access to a file once no longer makes TacTrace forget it.

### Fixes

- Lines close to a text label are easier to select. A label used to take clicks well outside its text; now it is selected only when you click on the text, and where a label and a line overlap, the one nearest the pointer is selected.
- Exports to KML, KMZ, PDF and SVG map sheets now leave out what is in a hidden group, as the map does. ORBAT Mapper scenarios treat it as hidden.

## 1.60.0 - 2026-12-29

### New

- Describe a Map: choose **Add description** under its name in the **Layers** tab. The text is saved in the Map File.
- Rename the flag images you have added, and remove those no symbol uses. Choose **Manage flag images…** in the flag list.

### Improvements

- The examples now show their description from the gallery under the Map's name, followed by notes on the source where there are any.
- Set the flag of several symbols at once. Select them and choose a flag under **Flag** in the **Details Panel**, or change how their flags look under **Flag style**. It is one step to undo.
- The Chinese Spring Offensive, 1951 example now has an ORBAT for each side. Open the **ORBAT** tab to see how the units on the map fit into corps and army groups. A division shown on both 22 and 30 April is one Unit there, so a change to it shows in both places.
- A flag image you add is now listed under the name of its file.
- A flag image now stays in the Map when no symbol uses it, instead of disappearing.
- Flags beside the frame can be a pennant, a triangle that points right. Choose **Pennant** under **Shape**.
- Block Arrows have a **Rear style**, as Flow Arrows do: flat, notched, rounded or open.
- The ticks of a Ticked Line can be centered on the line, as on a map's railroad. Choose **Centered** under **Tick side**.
- Set **Base line width** to make a Ticked Line heavier than its ticks. The Chinese Spring Offensive, 1951 example now draws its lines this way, as on the original map.
- When the sidebar is narrow, only the open tab shows its name and the others show their icons. Previously every name was cut off.
- The app menu now offers just **Light** and **Dark**. TacTrace still follows your system's theme until you choose one, and the command palette can go back to it.
- **Load configuration…** is now at the bottom of the start page.

### Fixes

- Suspect symbols with **Fill visible** turned off now have amber lines. Their color was missing before.
- Selecting a symbol and then something else no longer adds an **Edit symbol** step to undo when you changed nothing.
- The **Details Panel** no longer scrolls sideways when several symbols are selected. The row of align buttons that ends with **Collocate** now wraps when there is no room for it.
- The Chinese units in the Chinese Spring Offensive, 1951 example were marked one echelon too high. A Chinese army was the size of a corps, so the armies are now marked XXX and the army groups XXXX.
- Clicking the option already chosen in the settings of a **Viewshed** no longer clears it.

## 1.59.0 - 2026-12-26

### New

- **Show flags**: turn off every flag on the Map at once under **Flag style…** in Settings. The symbols keep their flags and settings, so you can bring them back at any time. The choice is saved with the Map and followed by exports.

### Fixes

- The legend of the Chinese Spring Offensive, 1951 example lines up with its samples when you open its Map File in the standalone version. Previously the text ran under them.

## 1.58.1 - 2026-12-26

### Improvements

- The Chinese Spring Offensive, 1951 example is closer to the original map. It now has the division and corps boundaries, all five UN defense lines and a legend. Chinese and North Korean units are red boxes marked PLA or NK, units shown on 30 April have a pale blue fill, and some positions of that date are corrected.

### Fixes

- The **Country** text of a symbol now shows on units, aircraft, spacecraft, ships and submarines too, at the top right of the frame as in MIL-STD-2525E. It used to be missing there, and on other symbols it showed only beside other text.

## 1.58.0 - 2026-12-25

### New

- **Flags on symbols**: show whom a unit belongs to with a country's flag, NATO's, the UN's or an image of your own. Choose it under **Flag** in the **Details Panel**. Under **Flag style…** in Settings, set how all flags on the Map look: beside or inside the frame, at which side or corner and how large, and square, rounded, round or a shield. A symbol can have a look of its own. Flags are saved with the Map and drawn on pins and in PNG, KMZ, SVG and PDF exports. The standalone version has every flag built in, so they work offline too.
- **Map styles by address**: use a map server of your own, or any other MapLibre style. Choose **Add map source…** in the **Basemaps** panel and enter the address of the style. It becomes the basemap and stays in the list on this device. A Page that saves it saves only its name, never the address or a key in it. If its server is down when you open TacTrace or the Page, choose **Retry** in the list once it is back.
- **Ticked Line**: a new Generic Graphic, a line with evenly spaced ticks on one side, as maps often mark a defended position. Set the length, spacing and angle of the ticks, or drag the grip on one of them to change the length. **Reverse direction** moves the ticks to the other side. Turn on **Ticks at the ends** for a comb shape, with a tick right on each end of the line.
- **Chinese Spring Offensive, 1951**: a new example in the gallery, redrawn from the U.S. Army's official history of the Korean War: the Chinese drive on Seoul in April 1951, with Ticked Lines where it was stopped and flags for the nine countries shown on the UN side.

### Improvements

- The Battle of Antietam example now marks the Confederate guns with small combs, as the West Point atlas does, instead of artillery symbols.
- The Victory over Japan example has smoother arrows that follow the Allied routes on the original map more closely.
- The address of a PMTiles archive in **Add map source…** must now end in `.pmtiles`, apart from a query. Any other address is taken for a map style.
- There is now one place for basemaps, the **Basemaps** panel, instead of several menus that each had a part of it. Open it with the button on the map, or with **Basemaps…** under **View** in the app menu, in Settings, or in the command palette. The Atlas options, the basemap color and what the Page saves are now only there.
- For a quick switch, right-click the map, or press and hold on a touch screen, and pick one under **Basemap**. **Map style** is gone from that menu; use **Style** in the panel instead.
- **Open PMTiles or MapBundle…** is now under **File** in the app menu.
- Map files made by hand or by a script could hold text, pin, circle, line, arrow, rectangle and polygon annotations that TacTrace kept but never showed. They are now left out when you open such a Map, and TacTrace tells you how many. Use the shapes in the **Annotations** tool instead, which are saved in another way and are not affected.
- Map Files made by hand or by a script can now leave out fields with an obvious value: whether an Item, a Layer or a Graphic Group is visible or locked, the opacity of a Layer, or the Atlas options of the basemap a Page saves. Previously TacTrace refused to open the whole Map.

### Fixes

- An SVG image whose file states no width and height, or only one of them, now shows on the map and in exports. Previously it was added to the Map but stayed invisible in Chrome and Edge, and one with only a width or a height could not be added in Safari. Maps already saved with such an image show it when you open them.
- Pressing Escape to close a menu, list or dialog now closes only that. Previously it could also discard an unfinished edit on the map, or clear the selection.
- PNG exports always show every Collocation. Previously one was missing now and then.
- Undoing or redoing a paste leaves the rest of the Map as it is. Previously it also took back what you had changed for the whole Map since, such as **Label placement**, **Echelon sizes** or the names of the Map and its Pages.
- Pasting the same image from another Map more than once saves it only once, so the Map File stays smaller.
- The standalone version now accepts SVG images in browsers such as Safari that refused them with "The I/O read operation failed" when it was opened as a file.

## 1.57.0 - 2026-12-23

### New

- **Atlas colors**: set the color of the land, the water, and the coasts and rivers on the Atlas basemap, in **Atlas options** in the **Basemaps** panel. Start from **Vintage** (cream land, slate blue water) or **Grayscale**, or choose your own. Names, borders and elevation bands follow the land color, so dark land works too. The colors are saved with a Page that saves its basemap.

### Fixes

- MilX archives (`.milxlyz`) zipped again on a Mac now import. Previously the hidden files macOS adds stopped the import.
- Maps saved on the globe now open reliably. Previously one could sometimes fail to open with "Style is not done loading", most likely in a slow or busy tab.
- **Export Image** works on the globe again when **Optimize map detail** was left on from an earlier export. Previously the export was refused, and the setting could not be turned off.

## 1.56.1 - 2026-12-22

### Improvements

- On phones, the basemap button is back at the top right of the map. It opens and closes the **Basemaps** panel.

## 1.56.0 - 2026-12-22

### New

- **MapBundles**: open a `.mapbundle` file, or its address, to use the map styles inside it, offline included. Its styles appear in the **Basemaps** panel under the bundle's name, and in the **Basemap** menus. Choose **Add map source…** in the panel, or drop the file on the map. **Zoom to coverage** takes you to its area. A bundle stays open until you reload. Its elevation data is used for terrain and terrain analysis, unless an elevation archive is in use; then TacTrace offers it.
- **Potential B-29 bases, 1944**: a new example in the gallery, redrawn from the U.S. Army Air Forces official history with the range tools: a radius of action of 1,600 nautical miles from Chengtu, Kharagpur, Ceylon, Luzon, Saipan, Darwin and the Aleutians, drawn with Range Sectors, Range Rings and a Range.
- **Victory over Japan**: a new example in the gallery, redrawn on the globe from General Marshall's 1945 report: the territory and waters Japan still held, the limit of its farthest advance, and the Allied supply lines and offensives as branching Flow Arrows, over an Atlas basemap with a color filter that matches the print.
- **Ellipse**, **Arc**, **Corridor** and **Orbit**: four new Generic Graphics. Draw an Ellipse or Arc with two clicks, the center and the end of its long axis, then drag its grips to set each radius. A Corridor follows a centerline at a set width, and an Orbit is a racetrack between two points.
- **Launch Area**, **Defended Area** and **Ship Area of Interest**: the elliptical maritime control areas of MIL-STD-2525E. Launch and Defended Areas have a **Doctrinal color** option, which draws them in the orange or gray the standard allows, over a transparent fill.

### Improvements

- The basemaps behind the separate button at the top right of the map are now in the **Basemaps** panel, under **Browse online basemaps**, on phones too. Search them, or filter by provider, category and type (vector or raster), and hide those that need a key you haven't entered. Try as many as you like, and click a selected one again to turn it off: those on the map when you leave the catalog stay listed in the panel and the **Basemap** menus until you remove them, one by one or with **Clear online basemaps**. If one needs a provider's key, TacTrace asks for it there; keys you have entered before still work.
- Online labels, traffic, railway and trail layers, marked **Background** in the catalog, draw over the basemap, listed in the panel to hide, reorder or remove, and stay when you pick another basemap. The switch for stacking basemaps is gone.
- The basemap picker is now a **Basemaps** panel that stays open while you use the map, so you can compare basemaps in several places. It opens above its button, moves to the other side while the Details Panel is showing there, and steps aside on narrow windows. Each archive and bundle is listed once, with its settings, and its **Style** is picked the same way for both. The slider that fades the basemap and backgrounds together is called **Overall opacity**. **Save look to page…** is in the **⋯** menu at the bottom of the panel.
- A vector PMTiles archive is now a basemap: it is shown when you add it, listed in the **Basemaps** panel and the **Basemap** menus, and replaced when you pick another. To draw one over another basemap instead, choose **Show as background** in its **⋯** menu. Raster archives, and vector archives you added earlier, stay backgrounds.
- When the basemap is a file that needs opening again after a reload, a notification offers to open it.
- **Add map source…**, in the **Basemaps** panel, opens a dialog just for adding: drop PMTiles archives and MapBundles on it, choose them, or give an address. It explains what each becomes. You can also drop them on the panel.
- The **PMTiles** menu is now **Map sources**, with **Open PMTiles or MapBundle…** and **Basemaps…**. **Map flavor** in the map's right-click menu is **Map style**.
- **Load configuration…** moved to the **File** menu.
- The **Basemaps** panel lists every PMTiles archive and MapBundle you have added, not only backgrounds: choose one as the basemap, change its style, and zoom to, reorder or remove a source. On phones the panel is a sheet, opened with **Settings › Basemap › Browse & customize…**, with everything the panel has: basemap previews, sources, opacity, fade, color and what the Page saves.
- A map source on the map that covers nothing in view says so in its row, with a **Zoom to it** button, instead of leaving the map empty without a word.
- A map source that isn't open says why in its row, with a button to allow access, select the file again or retry the server.
- TacTrace asks whether a PMTiles archive holds imagery or elevation data before drawing it, when its tiles could be either. Files added together get one question. Elevation data no longer appears as colored noise first, and the **Elevation archive** checkbox for addresses is gone.
- The **Basemaps** panel has an **Elevation data** section when there is more than one source: choose online data, your elevation archive or an open MapBundle's own for 3D terrain, hillshade and terrain analysis. The archive's state and **Remove** are there too, and the **Terrain** menu sets the same choice.
- Switching to online elevation data keeps your elevation archive. The **Terrain** menu offers **Use online elevation data** while you have an archive, and then the archive by name to switch back, without finding the file again where the browser still has access to it. The choice is kept when you reopen TacTrace; only removing the archive forgets it.
- Adding map sources shows fewer notifications: none while the **Basemaps** panel is open and shows the new source, and otherwise one short one, also for several files, with **Undo**. **Undo** takes the source away and puts back the basemap and elevation data that were in use before.
- A PMTiles archive that can't be opened is no longer left in the list. Its address stays in the field to try again, with the reason below it.
- Removing a map source or elevation archive can be undone from the notification, without finding the file again.
- Adding a file or address that is already listed chooses it, instead of listing it twice.
- The **Atlas options** are directly under the basemap cards in the **Basemaps** panel. The line at the bottom says whether the Page saves this basemap, with **Save to page**, or **Revert** and **Update page** once you show another; **Use on all pages** and **Remove from page** are in its **⋯** menu.
- A raster basemap, such as **Norgeskart Topo**, says which basemap it is drawn over, as that one still shows where the raster has no tiles. Change it with **Beneath** in its row.
- Stack raster basemaps, such as maps of different countries: **Show as background** in a raster's **⋯** menu draws it over the basemap, and it stays when you pick another. **Use as basemap** turns it back. Each online background has its own **Opacity**, so the maps beneath show through, and a Page that saves its basemap saves it too.
- The line at the bottom of the **Basemaps** panel names the basemap the Page saves once you show another, so you know what **Revert** brings back.
- Basemap names are shown in full, beneath their previews, and **Fade toward** shows only while **Overall opacity** is below 100%.
- Change the order of backgrounds with arrows in their rows, instead of in the **⋯** menu.
- With more than three basemaps added, the **Basemaps** panel lists those you have used since it opened, and **Show all** lists the rest.
- Halos, terrain, the Grid and map navigation saved with a Page now offer **Update page** and **Revert**, as the basemap does, instead of **Save to page** and **Back to saved**.
- The back button stays in view while you scroll **Browse online basemaps** and the **Color** and options views.
- In the **Color** and options views of the **Basemaps** panel, Escape goes back to the basemaps before it closes the panel.
- A **Sector** whose inner point sits on its anchor is a pie slice, and one whose edges share an azimuth is a full ring. A viewshed on either looks over all the ground it draws.
- Turning or scaling a **Sector** or **Range Sector** with the transform box keeps its sweep and radii.
- Importing a MilX layer brings in its ellipses, and keeps the hatched fills of free-drawn shapes and shapes drawn without an outline.
- Range Rings and Range Sectors can run their labels along the ring, or bend them to it.
- Saving a basemap from a PMTiles archive or MapBundle to a Page now tells you that only its name is saved, and that others need it open. Where it is missing, TacTrace names it and offers **Open file…**; opening it shows the basemap as the Page saved it, in the saved MapBundle style.

### Fixes

- When a basemap can't be reached, the map keeps the one it has, instead of going blank first.
- Picking a basemap while an online raster basemap is showing replaces it, instead of changing the map hidden beneath it.
- The **Viewshed** tool draws its circle without a fill, even after you have drawn a filled shape, so the fill no longer hides the viewshed.
- Two vector PMTiles archives with the same theme both show their road shields and icons.
- The labels in the FM 3-90 **Area defense** demo are readable on dark and satellite basemaps.
- Pressing a button in a notification no longer closes the dialog behind it.
- On phones, notifications no longer cover the toolbars, and those about map sources have a close button.
- Moving through the map sources with the arrow keys no longer opens the browser's file picker. A basemap whose file needs opening again has a button for it.
- After you answer what a PMTiles archive holds, the keyboard is back at **Add map source…** instead of the top of the app.
- **Retry** works for an elevation archive whose address carries a signature.
- Screen readers announce the basemap and background opacity sliders by name.
- When a PMTiles archive can't be read from its server, TacTrace says why, such as that the server could not be reached, instead of blaming the file.
- Drawing or editing a long-range **Range Sector** no longer swaps its edges or turns it into an almost full circle.
- An air corridor dropped from the graphics browser gets a width that suits the zoom, instead of closing up into a line when zoomed out.
- Terrain analyses of an area follow it while its width or size is dragged, not only once you finish.

### Under the hood

- Updated control-measures to 0.56.0, tactical-draw to 0.46.0 and the MapLibre adapter to 0.20.1.

## 1.55.1 - 2026-12-20

### Fixes

- Dragging a graphic on the globe keeps its size and shape, and its transform box and highlight outline stay straight there.
- Pins over 3D terrain sit on the ground again.
- Boxed labels fit their text again, and their corners shrink to suit small text.
- Range Rings keep their outer ring when the radius point falls just short of it.

### Under the hood

- Updated control-measures to 0.54.0, tactical-draw to 0.45.0 and the MapLibre adapter to 0.19.0.

## 1.55.0 - 2026-12-19

### New

- **Range graphics**: Range, Range Rings and Range Sector sit beside Distance and Area in the **Measurement** menu on both toolbars. Range Rings and Range Sector draw as translucent bands. The **Details Panel** shows their distances in the graphic's unit and azimuths in degrees true; type an exact value to move the graphic, as one undo step. **R** draws the last one picked again.

### Improvements

- **Label placement** explains its designation split more plainly: the setting is now **With a Higher Formation**, and says the Unique Designation moves only on symbols that have one, as West Point sets a regiment of the 18th Division as “56 ⊠ 18” but a lone regiment as “⊠ 56”.
- Boundary and other line unit labels sit a little further from the echelon glyph, so parentheses no longer cut into it when zoomed out.

### Fixes

- Point control measures keep their own label layout under every **Label placement** style. Previously a style could move their labels like a unit's.
- Dragging a Circle, Sector or Radar Search Doctrine, by its center or its body, keeps its size. Previously it shrank or grew when moved north or south.

### Under the hood

- Updated control-measures to 0.53.0, tactical-draw to 0.44.0 and the MapLibre adapter to 0.18.14.

## 1.54.0 - 2026-12-18

### New

- **Label placement**: place a symbol's text labels beside, above, below or at the corners of its frame, turned to read up or down or upside down, and aligned the way atlas maps set them. **Settings → Label placement…** sets how every symbol on the Map draws its labels: start from a preset, West Point, after the West Point atlas maps, or Front line, which labels hostile units differently from friendly ones, and drag labels around a sample symbol with your own text, put them in order, change the font, size and spacing, wrap long labels onto more lines, or anchor labels on the frame's outline or its bounding box. Any style can place hostile, neutral or unknown symbols' labels their own way: pick the identity above the sample. A single symbol can place its labels its own way on the **Placement** tab of its **Text amplifiers** dialog. The West Point preset sets a regiment beside its division as “56 ⊠ 18”, and any style can do the same under **Unit and parent**. Labels you don't place stay where they always were. Placement is saved with the Map, can be undone, and is drawn in Image Export, map-sheet PDFs and KMZ.
- **Show in Layers**: find the selected items in the **Layers Panel**. Press **Shift+L**, or pick **Show in Layers** from the map's context menu or the **Details Panel**'s **More actions**: the Layers tab opens with each item's Layer, group and Collocation unfolded, and its row scrolls into view and flashes.
- **Trip Wire**: a new protection line control measure, a line with a “t” above its middle, drawn in the unit's identity color. MilX files with Trip Wires now import them.

### Improvements

- Label placement can size one label on its own, such as a designation set larger than the labels under it, and join labels on one line with a slash between them, as in “A/2-13”: drop a label on either end of another, or turn on **Same line as previous**. A single symbol can scale all its labels with **Label size** on its **Placement** tab, or give one label a size of its own. A symbol's own placement now survives switching the Map's style away and back.
- The **Text amplifiers** dialog is redesigned around one live preview beside its controls, with **Fields** and **Placement** tabs. Click a label on the preview to edit its text, including each part of a row such as “A/2-13”. The common fields come first and the rest fold under **Additional fields**, the standard positions diagram moves into a popover, and the buttons at the bottom stay in view. On a phone the preview sits beside the controls when held sideways and shrinks while you type when held upright.

### Fixes

- Hovering a Collocation's members in the **Details Panel** no longer leaves their outline on the map. Previously, selecting the Collocation or clicking a member row swapped the panel under the pointer and the outline stayed through zooms, Page switches and a dissolve.
- Changing **Label placement** redraws a selected symbol as soon as the dialog closes. Previously it kept its old labels until it was deselected; the same went for a selected symbol when the Halo setting changed.

### Under the hood

- Updated control-measures to 0.51.0, tactical-draw to 0.42.3 and the MapLibre adapter to 0.18.12.

## 1.53.0 - 2026-12-15

### New

- **License**: TacTrace now has a license. Anyone may use it for free, modify it for their own or their organization's use, share unmodified copies, and host an unmodified copy publicly if access is free and the site links to the official one. **About** summarizes what it allows; the new **Licenses** page has the full text, which may change over time, and the licenses of the open-source software TacTrace includes.

## 1.52.0 - 2026-12-13

### New

- **Basemap color** (experimental): **Adjust color** in the basemap picker grades the map's colors. Pick a look such as Muted to make symbols stand out, or Dusk, Night, Night vision, Night mode, Thermal or Red light to set a scene. Fine-tune brightness, contrast, saturation, gamma, tint, sharpen, vignette and grain, or hold **Hold to compare** to see the original. A look applies to the basemap only, or to the whole map, symbols included. It is remembered on this device, saved with a Page's own basemap, and drawn in Image Export. CRT, Amber CRT, Comic, Old paper, VHS, Glitch and Heat haze are there just for fun. On a phone, pick a look under **Settings → Basemap color**.
- **Change type**: the **Details Panel** of a placed control measure offers the other types its points fit, so a measure can become another kind without being redrawn. The change is one undo step and is kept when the Map is saved. Doctrinal control measures and Generic Graphics do not change into each other.

### Improvements

- Picking an Item, Unit, Graphic Group or Collocation in Map Search plays a short ring around it once the map comes to rest, so it stands out from its neighbours. With reduced motion the ring only fades.

### Under the hood

- Updated control-measures to 0.50.0, tactical-draw to 0.42.2 and the MapLibre adapter to 0.18.11.

## 1.51.0 - 2026-12-12

### New

- **Search the Map**: typing in the command palette now finds Items, Units, Pages, Layers, Graphic Groups and Collocations on every Page of the Map, listed around the matching commands, and tolerates typos and partial words. Items match on their name, the Text Amplifiers T, M, F, AA, G and H, and the text of a Note. Picking a result switches to its Page, selects it and brings it into view, zooming in from far out only as far as needed to show the Page's content. Start with **>** to search commands only.

## 1.50.1 - 2026-12-11

### Improvements

- Pressing a member's position mark selects its Collocation, and dragging the mark moves that member in the same press. A single click on a mark selects the Collocation and keeps it selected. Previously the Collocation had to be selected first, and a drag on a mark of an unselected Collocation moved the map instead.

### Fixes

- Pressing Escape to finish editing a Collocation keeps the changes made while it was selected, such as moved member positions. Previously Escape undid them all, so dragged member marks jumped back to where they started.

### Under the hood

- Updated tactical-draw to 0.42.1, the MapLibre adapter to 0.18.10 and the map sheet to 0.10.5.

## 1.50.0 - 2026-12-10

### New

- **Airspace corridors**: draw the seven MIL-STD-2525E corridors — Air Corridor, Low-Level Transit Route, Minimum-Risk Route, Safe Lane, Standard Use Army Aircraft Flight Route, Transit Corridor and Special Corridor. A corridor runs through its anchor points at a true ground width, with a numbered ACP circle at each point, a label on every segment, and a box beside the first segment listing its name, width and altitudes. A new corridor starts at a width that suits the zoom it is drawn at, so one drawn over a whole continent is visible straight away. In the **Details Panel**, the width and the minimum and maximum altitudes are shown in the unit the box uses (feet or meters), each altitude with its AGL or MSL datum; an altitude left empty has no row in the box.
- MilX files with air corridors now import them as corridors at the width the file gives.

### Improvements

- Symbols drawn with a soft halo sharpen quickly after a zoom instead of staying blurry for several seconds, and the map no longer stalls while they are prepared.

### Fixes

- A number typed into the **Details Panel** is kept exactly as typed. Previously some fields shifted it onto their step, so typing 50000 could store 50001.
- Control measures that cross the 180° meridian are drawn the short way instead of around the whole world, and a point dragged across it stays with the rest of the measure.

### Under the hood

- Updated control-measures to 0.49.0, tactical-draw to 0.41.0 and the MapLibre adapter to 0.18.9.

## 1.49.3 - 2026-12-07

### Improvements

- Zooming past symbols drawn at ground size stays smooth: the map no longer stutters while their sharper versions are prepared, and once the map stops they all sharpen at once instead of one after another.

### Under the hood

- Updated the MapLibre adapter to 0.18.6.

## 1.49.2 - 2026-12-06

### Improvements

- On the **Satellite** basemap, hillshade is now blended into the imagery instead of drawn over it, so the imagery keeps its color instead of turning grey under the shading.
- **Faster busy maps**: maps with many Graphics pan, zoom and drag much more smoothly. With 500 Graphics in view, moving the map loads about 15 times fewer tiles and no frame takes longer than 50 ms, and zooming no longer redraws Graphics that haven't changed.

### Fixes

- Holding an arrow key or **+**/**-** to move the map no longer pauses after the first step. The map moves smoothly from the moment the key is pressed, and keys held together combine: **→** and **↑** pan diagonally, and **→** and **+** pan and zoom at once.

### Under the hood

- Updated MapLibre GL JS to 6.21 and tactical-draw to 0.40.1.

## 1.49.1 - 2026-12-05

### Improvements

- **Spread-out animation**: choose how a Collocation moves between stacked and spread out: **Fly**, **Fade** or **None**. Find it under **Symbols** in the Settings menu; the choice is kept on this device. Fly still fades instead when your system asks for reduced motion.
- The Settings menu is grouped into **Map**, **Symbols** and **Editing**. Tilting and rotation move into a **Navigation** submenu, pointer location, coordinate format and measurement units share a **Units & coordinates** submenu, and checkbox rows tick at the end of the row.
- The selection filter can narrow a mixed selection by Collocation: collocated members get a **Collocations** chip of their own, and the filter stays available even when what is left is one Collocation or one item.
- A Collocation's Bracket leaves more room around its members, so it clears their Halo.
- On Phosphor, lakes are drawn as a dim outline instead of a glowing coast, and fade in gradually as you zoom in, so a land of many small lakes no longer looks like a coastline.

### Fixes

- The Phosphor archive screen no longer draws fans of doubled scanlines along rivers.

### Under the hood

- Updated tactical-draw to 0.40.0.

## 1.49.0 - 2026-12-04

### New

- **Spread Scale**: a Collocation can now spread out as you zoom in. Switch on **Spread when zoomed in**, at the top of the **Stack** tab in the **Details Panel**, and TacTrace picks the furthest-out scale at which no members overlap; you can then type a **Spread Scale**, take it from **Use this view**, or pick again with **Where they fit**. The panel says whether the Collocation is stacked or spread out at the map's current scale, with a button that zooms across its Spread Scale so you can see the other state. Zoomed in to that scale or closer, each member stands at its own position with its own size, offset and rotation, and the members fly apart from the stack and back again (they fade instead when your system asks for reduced motion). A spread-out member is clicked and edited like any other symbol, offset included, and the top of its **Details Panel** names its Collocation, with buttons to select the whole Collocation and to zoom across its Spread Scale. Map sheets and image exports draw each Collocation stacked or spread out at their own scale.

### Fixes

- Ground-sized symbols and Collocations now grow smoothly as you zoom in. Previously they froze for a few frames at each whole zoom level and then snapped to size.

### Under the hood

- Dependencies updated, including tactical-draw 0.39.1.

## 1.48.0 - 2026-11-28

### New

- **Basemap hillshade look**: on Phosphor and Phosphor Amber, and on PMTiles basemaps drawn in either style, hillshade now glows faintly in the basemap's own green or amber over a soft black shadow instead of harsh grey and white. Hillshade follows the basemap's look, marked **Basemap default** in **Hillshade settings**, until you change a setting; **Use basemap look** goes back to it.

### Improvements

- Hillshade's shadow, highlight and accent colors each have their own opacity, so the relief can be lighter without losing its shape.
- Hillshade now draws beneath the basemap's roads, borders, coastlines and labels, so steep slopes no longer dim them.
- Labels above or below a Line, Paths, Classic Arrow or Split Arrow stay the same distance from the line at every zoom, instead of sliding while you zoom and jumping into place.

### Fixes

- A basemap that fails to load now shows a notice and keeps your graphics on the map. Previously the map could stay empty.
- Grid northing labels near the poles now name the correct cell.

### Under the hood

- Updated the drawing engine and the MGRS library.

## 1.47.0 - 2026-11-28

### New

- **Page Look**: a Page can now save its look beside its basemap: Halos and their style, hillshade and 3D terrain, the Grid's appearance, and whether the map may be rotated and tilted. Open **Save look to page…** from the basemap picker, the Settings menu, the Page menu, the command palette or a control's own menu, tick the parts to keep, and use **Use on all pages** to copy them to every Page in one undoable step. Changing a saved setting shows only on that Page until you pick **Save to page** or **Back to saved**, and never changes your device preferences.
- **Cold War plots**: the GIUK gap example becomes a two-page demo with a second plot over Phosphor Amber: a notional 1983 intercept plot of the Alaskan NORAD Region, with ground radars, the ADIZ and the DEW Line, an E-3 orbit and F-15 alert pairs meeting Soviet reconnaissance and bomber probes out of Chukotka. The existing link still opens the ASW plot.

### Improvements

- Locking tilt now turns off the tilt gestures instead of flattening the map, so a Page saved with a tilted view keeps it.

## 1.46.1 - 2026-11-27

### Improvements

- The **Naval** and **Naval Amber** basemaps are now called **Phosphor** and **Phosphor Amber**, like the matching map themes for PMTiles basemaps. Maps and settings that use the old names open on Phosphor.

## 1.46.0 - 2026-11-26

### New

- **Naval Amber basemap**: the amber phosphor variant of the Naval basemap, with black land and sea, glowing amber coastlines, dashed borders and letter-spaced labels.
- **Phosphor map themes**: vector archives in **PMTiles basemaps** can now be drawn in **Phosphor** and **Phosphor amber**, the look of the Naval basemaps, fully offline. Pick them under **Map theme** or from the map's **Map flavor** menu.

### Fixes

- The standalone download opens again. In 1.44.0 and 1.45.0 it showed a blank page.

## 1.45.0 - 2026-11-25

### New

- **Naval basemap**: a dark basemap in the style of a green phosphor display, with black land and sea, glowing green coastlines, dashed borders and letter-spaced labels.
- **GIUK gap ASW plot, 1985**: a new example in the gallery, drawn on the Naval basemap: a notional Cold War anti-submarine plot of NATO barriers and maritime patrol across the Greenland–Iceland–UK gap, with Northern Fleet submarines and a surface action group heading for the Atlantic.

### Fixes

- Maps show their graphics within a second even when the basemap is slow to load. Previously the map stayed empty until the basemap arrived.

## 1.44.0 - 2026-11-24

### New

- **Invasion of Sicily, 1943**: a new example in the gallery, redrawn from the West Point atlas: the Allied plan for the landings on 10 July 1943 and the Axis dispositions on the island, with the Allied task forces drawn as Collocations and grouped by Curly Brackets.

### Improvements

- A Curly Bracket's style (Style, Thickness, Tip length, Curvature, and its label's orientation and alignment) is remembered for the next Curly Bracket, whether you set it while drawing, while editing or in a Batch Edit. A Batch Edit of several Curly Brackets now offers these settings too.
- The color last set on any Generic Graphic starts the next one, whether you set it while drawing, while editing or in a Batch Edit. Previously only a color picked while drawing was remembered.

### Fixes

- A Curly Bracket's **Filled** setting now shows as a switch in the **Details Panel** and quick properties. Previously it was hidden.
- A filled Curly Bracket can be selected by clicking near its outline. Previously it needed a pixel-exact click.

### Under the hood

- Updated MapLibre GL JS to 6.19.

## 1.43.0 - 2026-11-23

### New

- **Curly Bracket**: a brace that groups everything between its two ends under a pointed tip. Drag the tip to set its depth, or off centre to move it along the span. It is filled with a tapered outline by default, or drawn as a single line, in a **Calligraphic** or **Typeset** style, with settings for thickness, tip length and curvature. Its label sits beyond the tip, along the span or level on screen, aligned left, center or right.
- **About TacTrace**: a page, linked from the start page header, on who can use TacTrace and what it costs, crediting it, the map data and its providers, printing, where your maps are stored, offline use, bringing in existing data, the licence and feedback, with example maps to open.

### Improvements

- Maps and examples load faster: their graphics are drawn once, on the basemap, instead of twice. Opening a link to a Page or Layer now jumps straight to it rather than animating there while the map loads.
- Switching basemaps or turning the globe on or off no longer redraws every graphic, and leaves an item you are editing open.

## 1.42.2 - 2026-11-22

### Fixes

- The Bracket of a ground-sized Collocation no longer flashes large for a moment after you zoom quickly.

## 1.42.1 - 2026-11-22

### Improvements

- Units in a Collocation now have the same halo as other symbols, following your **Halo** setting and style, so their designations are easy to read on imagery and dark basemaps. The soft glow leaves the spacing of the stack unchanged.

## 1.42.0 - 2026-11-22

### New

- **Collocations**: show two or more unit symbols that share a location as one portrayal, with HQs together on a Staff and the other units in a Bracket. Collocate a selection with **Collocate** in the **Details Panel** or by Alt-dragging it (Option-drag on Mac), and undo it with **Dissolve**. Drag members to rearrange them or to move them between the Staff and the Bracket, drop symbols in to add them, and drag the Bracket to resize it. The **Details Panel** sets the Collocation's size, arrangement, Bracket shape, leaders and other options, and the settings you last chose are used for the next one. Click a Collocation to select it whole and double-click a member to select it alone. In the **Layers Panel** each Collocation has its own row, which you can rename, hide, lock, drag, zoom to and dissolve. Collocations are kept through duplicate, paste and exports, and are saved with the Map.
- **PMTiles layers**: once a PMTiles archive is open, the basemap picker lists your archives, so you can show or hide each, set the opacity of imagery, reorder them, zoom to their coverage and remove them. The map follows an opacity slider as you drag it.

### Improvements

- Ground-sized symbols now shrink to 6 px when you zoom out, instead of stopping at 12 px, so they crowd the map less at small scales.

### Fixes

- On a phone, the lock in the Details drawer's header now locks every selected item, and unlocks them again. Previously it did nothing when more than one item was selected.

## 1.41.0 - 2026-11-18

### New

- **Align and arrange**: align, distribute, tidy up or lay out a selection in a row, column or grid, from the **Details Panel** or the right-click **Align** menu. Unit symbols line up by their frames.
- **Railroads on Atlas**: turn them on under Atlas options › **Show** › **Railroads**. They are off by default.

## 1.40.0 - 2026-11-16

### New

- **Graphic Groups**: group items in one Layer with **Ctrl+G** (**Cmd+G** on Mac) to select, move, scale and rotate them as one; **Ctrl+Shift+G** ungroups. Double-click a member (double-tap on touch) to select it alone. In the Layers Panel each group is a row you can rename, hide, lock and drag, and groups are saved with the Map.

## 1.39.0 - 2026-11-15

### New

- **Symbol line color**: draw a symbol's frame, icon, echelon and labels in one color of your own, such as red or blue ink on a white fill as on many historical maps. Set it in the Details Panel, the symbol's quick properties, the symbol library, or across a selection with Batch Edit. Like fill color, the line color you last chose is used for the next symbols you place. The fill keeps its own color, and every export draws the line color.

### Improvements

- The **World War II Asia-Pacific** example draws its units as the West Point plates do: Japanese units in red and Allied and American units in blue, on a white fill. On the Luzon map, the Shobu, Kembu and Shimbu Groups now carry their names inside their frames.

### Fixes

- Unit symbols no longer go missing after a map loads or its basemap changes. Ground-sized symbols, such as those on the World War II Asia-Pacific example, could stay blank until you zoomed.

## 1.38.0 - 2026-11-15

### New

- **Operation Barbarossa, 1941** example: a redrawn plate in the example gallery with the three army groups' main attacks as Flow Arrows, the encircled Soviet pockets, the ground taken by the end of September, and the German and Romanian armies and panzer groups in their 22 June positions.

### Improvements

- Snapping now lines up a Note's or an image's edges, not just its centre. Moving one snaps whichever corner or edge comes near a grid line or intersection, a corner scale snaps the dragged corner while the opposite one stays put, and a Note's width grip snaps the dragged edge.
- A moved control measure snaps by whichever of its points comes near a target, not just its first, and a multi-selection snaps by the corners and centre of its box as it moves.

### Fixes

- SVG and PDF exports now include filled shapes with holes, and lines that run partly outside the frame. Previously such shapes could be missing from the export.

## 1.37.1 - 2026-11-14

### Improvements

- **ORBAT** rows now find their Units on the map: selecting a row (a click, Enter, Ctrl- or Shift-click) selects its Unit's symbols on the current Page, and hovering a row outlines them. Rows with nothing on the Page leave the map's selection alone, and the view never moves.

## 1.37.0 - 2026-11-14

### New

- **Page Basemap**: a Page can save its own basemap with the Map: the base style, overlays, opacity, fade colour and the Atlas options. In the basemap picker (on a phone, **Settings › Basemap**), **Save with this page** keeps it, **Remove from page** drops it, and **Use on all pages** applies it to every Page as one undo step. A basemap picked on such a Page shows only there until you choose **Save to page** or **Back to saved**, so readers see the author's choice, and your own basemap is never changed. Parts your device lacks fall back with a notice while the saved basemap is kept. The examples now open with their own basemaps.
- **Atlas** now names villages and hamlets as you zoom in, so a battle-scale plate shows the places fought over instead of a blank map. **Smallest place** under Atlas options chooses how small a place is named: **Hamlets**, **Villages** or **Towns**. Stopping at villages keeps off the present-day housing estates that the map data counts as hamlets. The choice is saved with a Page that saves its basemap.

### Improvements

- **Use this size for new symbols** in a selected symbol's Details Panel makes new symbols match its size at every zoom: its screen size for a screen symbol, its ground size and anchor for a ground symbol. It is unavailable while the Map sizes new symbols by echelon.
- **Atlas** elevation bands gain **None**, which leaves the elevation tints off and skips downloading them.
- **Atlas** country and state names are darker, sit on a soft halo so borders and rivers no longer cut through them, and now win over town names where they collide, so they no longer disappear from the map.
- **Atlas** coasts and rivers are drawn in a softer, thinner blue, so borders read above them; river names no longer leave a cyan smudge on the land, and island names grow as you zoom in.
- **Atlas** place dots now come and go with their names, so the map no longer shows unnamed dots, and towns are named at every zoom instead of thinning out past zoom 8.

## 1.36.0 - 2026-11-14

### New

- **Notes**: framed boxes of formatted text pinned to the map, for title blocks, callouts and labels. Add one from the annotation tools, then write its content in Markdown (headings, paragraphs and lists) and pick a frame from previews, including atlas-style title, friendly and enemy frames, solid or dashed. A plain Note takes any colour, one alignment and a Regular, Italic, Light or Caps style. Notes have their own width, scale and rotation, scale with the ground as you zoom, can be edited several at a time, and appear in every export. A Map with Notes can't be opened in earlier versions of TacTrace.
- **World War II Asia-Pacific** example: two West Point atlas plates in the example gallery, each with its own card and source link: the Japanese offensive into Southeast Asia in December 1941, and the final operations on Luzon from February to July 1945.
- **Rivers** and **Lakes & reservoirs** under Atlas options' Show leave present-day inland water off the plate, for a river that has since moved its course or a reservoir dammed after the period mapped. Hiding rivers also hides their names. The map data doesn't tell natural lakes from reservoirs, so large lakes such as the Great Lakes and the Dead Sea go too, while the sea (the Caspian included) always stays. Elevation tints still come from present-day terrain.

### Improvements

- **Reverse direction** now works on a multi-selection: every selected control measure with a direction runs the other way, as one undo step, while those without one, such as circles, are left as they are. It sits in the Details Panel's footer beside Reset size and in the mobile toolbar's menu, and the new **R** shortcut runs it for the measure being edited or the whole selection.
- The **Measurement** shortcut moves from **R** to **M**, so **R** can reverse direction.
- **Fit to Selection** (Shift+3, also in the View menu, the command palette and beside the filters of a multi-selection's Details Panel) zooms and pans to whatever is selected, beside Fit to Items, which frames everything visible.
- A multi-selection can now be narrowed by **status** and by **echelon** as well as by kind and identity. In the Details Panel, switch off Planned, or Battalion/Squadron, to drop those items from the selection, and switch the chip back on to add them again. Control measures count by their own status and echelon.
- Opening a Map last edited in a newer version of TacTrace now leaves out only the Items this version doesn't know and tells you how many were left out, instead of failing to open. A Draft holding such Items isn't opened, so they can't be lost by saving over them.
- The **Campaign in the West, 1940** example's title block is now a Note, and the **FM 3-90 Tactics** single envelopment draws its lines of contact as Line of Contact graphics.

## 1.35.0 - 2026-11-11

### New

- **Line of Contact**: a new control measure, drawn with hostile color by default.
- **Reverse direction**: a new item in the Details Panel's Editing row and the mobile toolbar's menu that runs a control measure the other way, as one undo step. It shows whenever the measure can be reversed.

### Improvements

- Map text on control measures is set in Noto Sans Medium, which reads more clearly over a basemap.
- On a desktop, the start page for returning visitors widens so the examples sit two abreast with larger thumbnails beside your maps. Long source citations are shortened to two lines, with the full text on hover.
- The example gallery shows three columns on wide screens, and cards side by side end at the same height. Example cards on the start page also match in height within each row.
- The example gallery now opens with the 1940 Campaign in the West and Battle of Antietam maps, and the example thumbnails are sharper and show the terrain.

### Fixes

- Control-measure options you haven't set show what the map draws. Previously they read as off, the first choice or the minimum, so the Line of Contact's Hostile color showed off while it drew red.

## 1.34.0 - 2026-11-09

### New

- **Supply routes**: Main Supply Route (MSR), Alternate Supply Route (ASR) and Traffic Route, with optional traffic arrows.

### Fixes

- Labels at a line's ends or along it, such as Light Line's "LL" and Phase Line's "PL", stay beside the line when you zoom. A label you dragged earlier may shift by about half a line of text.
- A **Flow Arrow**'s Main Attack head no longer draws a stray line across a curved or bending shaft.
- The **Elevation Profile** of a **Split** or **Flow Arrow** shows every flow, not just the trunk.

## 1.33.0 - 2026-11-08

### New

- **Battle of Antietam** example: a new map in the example gallery on the start page, showing Sharpsburg and vicinity at dawn on 17 September 1862.

### Improvements

- **Flow** and **Split Arrows** can edit several flows at once: Shift or Ctrl/⌘-click flow buttons, Shift-click flows on the map, or press **All**. A settings change or grip drag applies to every selected flow that has that field, as one undo step, and fields that differ read **Mixed**. Flow fields now sit last in the Details Panel under a heading that names what they edit, and the whole-arrow fields that share a name with them say **Default** or **Trunk**. Pressed choices such as flow buttons, Fill, Line pattern, Stroke width and Status are easier to see.
- The **Atlas** basemap can leave out borders, cities, all labels or only some kinds of label, such as country names. The elevation bands and these choices now sit under **Atlas options** in the basemap picker, which keeps the picker smaller; on a phone they are under **Settings › Atlas options**.
- The **Atlas** basemap now starts with the five-band **Alpine** elevation bands. A choice you already made is kept.
- Self-hosted installations can point the **Atlas** basemap at their own vector tiles, fonts and elevation data, including PMTiles archives, with a `sourceType: "atlas"` entry in the map configuration. Atlas now tints the elevation data configured for terrain.

## 1.32.0 - 2026-11-06

### New

- **Atlas** basemap in the style of military history atlas plates: elevation tints, pale cyan water, light grey borders and letter-spaced country names, plus state borders and names in the United States. Elevation gains detail as you zoom in. Choose it from the basemap picker, then pick where the tints start under **Elevation bands** (on a phone, under **Settings › Basemap**): **Lowland** (200, 400 and 800 m) for low ground such as Northwest Europe, **Upland** (500, 1,000 and 1,500 m) for mountainous ground such as North Africa, **Highland** (1,500, 2,000 and 2,500 m) for high plateaus such as the American Southwest, or **Alpine** (100, 200, 500, 1,000 and 2,000 m), a five-band scale for the Alps and the Italian front.

## 1.31.0 - 2026-11-06

### New

- **Campaign in the West, 1940** example: a recreation of the West Point atlas map of the opposing dispositions and the German and Allied plans for the Battle of Flanders, May 1940. It opens on the German plan.
- **Select all in layer** selects every selectable Item in a layer, from a button on the layer row in the **Layers** panel or from the row's menu.

### Improvements

- The example gallery loads faster: its thumbnails are a fraction of their former size.
- The standalone download is smaller. The historical examples (Napoleon's Russian campaign and Campaign in the West, 1940) are now only in the web app.

### Fixes

- Ctrl/⌘ + C with text selected on the page, such as a label or a value, copies that text. Previously it copied the selected Items instead.

## 1.30.0 - 2026-11-05

### New

- **Split Arrow**: a line arrow, like the Classic Arrow, whose shaft splits into flows that can merge again, each free tip ending in its own arrowhead. Ctrl/⌘ + drag from a point pulls out a new flow; drop its tip on another flow to merge them. On touch, turn on **Add flow** first.
- The **Details Panel**'s **Flow** section for a Split Arrow labels each flow, places its label, and sets its own arrowhead style and size, with **Reverse**, **Detach tip**, **Remove flow**, and resets back to automatic label placement or the arrow's head size. Ctrl/⌘ + drag an arrowhead's grip to size every head at once.

### Improvements

- Lines, Arrows and Split Arrows can put their label above, on or below the line. Lines and Arrows can also slide the label along the line, under **Advanced**.
- Arrowheads on a dashed Arrow stay solid; only the shaft is dashed.
- Generic Graphics have a **Line pattern**: Solid, Dashed, Long dash, Dotted or Dash-dot, in the **Details Panel** and when editing several at once. A Generic Graphic saved as Planned opens with the Dashed pattern.
- A **Text halo** switch for control measures draws a contrasting halo behind their labels so they stay readable over busy basemaps, in the **Details Panel** and when editing several at once.
- The basemap picker has a **Basemap opacity** slider and a **Fade toward** color that dim the basemap without dimming anything you've drawn. Image exports keep the fade.
- The basemap picker stays open after you choose a basemap, so you can compare them.

### Fixes

- Alt+clicking a point on a line or arrow to delete it keeps the graphic in edit. Previously, on a thin line the graphic was often deselected as well.

### Under the hood

- Updated the tactical graphics engine to 0.27.

## 1.29.0 - 2026-11-05

### New

- **Minard's Russian campaign** example: a redrawing of Charles Minard's 1869 flow map of the French army's losses in Russia, 1812–1813, with Flow Arrows for the advance and retreat and the temperatures on the retreat below.

### Improvements

- Block Arrows and Flow Arrows keep the size set by your first two clicks as you add points. Previously each new point made the whole arrow wider.
- A newly drawn Block Arrow gets standard arrowhead proportions: its shaft is a third as wide as the head instead of a twelfth.
- A Flow Arrow is drawn tip first, like the other arrows.
- The start page shows its actions above the examples.

### Fixes

- A Map File that uses a legacy 20-digit SIDC now opens, with the symbol upgraded to its Edition E form as imports already do. Previously the file was refused.

### Under the hood

- Updated the tactical graphics engine to 0.25.

## 1.28.0 - 2026-11-04

### New

- **Flow Arrow**: a solid Generic Graphic arrow whose body splits into flows, each ending in its own arrowhead, and flows can merge again. Ctrl/⌘ + drag from a point pulls out a new flow; drop its tip on another flow to merge them. On touch, turn on **Add flow** first; it switches off after each flow.
- The **Details Panel**'s **Flow** section picks a flow and sets its own arrowhead, width and arrowhead size, with **Reverse**, **Detach tip**, **Clear point widths** and **Remove flow**. Width grips shape each flow point by point.
- **Double-headed arrows**: a Classic Arrow's **Tail arrowhead style** draws a head at its tail too. The tail head matches the tip's size until you resize it with its own handle; Alt+click that handle to match the tip again.
- Six new Classic Arrow head styles for marking distances and extents: **Stop**, **Bar**, **Slash**, **Dot**, **Origin** and **Hollow**.

### Improvements

- Arrowhead style pickers show a small drawing of each style.
- Dragging the T label of a Line or Classic Arrow onto its line opens a gap in the line under the text. **Label padding**, under Advanced, widens the gap.
- Gaps cut for labels shrink with the label as you zoom out and close once it hides.
- Smooth Block Arrows place their curve points where the bends are, so long, sweeping bends stay round and nearly straight stretches use fewer points.
- Ctrl + drag on a point of the graphic you're editing now acts on that point (on a Flow Arrow it pulls out a new flow) instead of starting a box selection.

### Under the hood

- Updated the tactical graphics engine to 0.24.

## 1.27.1 - 2026-11-03

### Fixes

- PDF, SVG and KMZ exports draw a symbol's **Unit count** as a stack of frames. Previously every symbol exported as a single unit.

## 1.27.0 - 2026-11-03

### New

- **Unit count**: a symbol can portray up to 6 units, drawn as a stack of frames. Set it in the **Details Panel**, Quick Properties, the symbol library or batch edit.

### Improvements

- The **Graphics** tab lists Attack by Fire and Support by Fire under Mission Tasks too, and sorts each section alphabetically.

## 1.26.0 - 2026-11-01

### New

- **Area defense** demo: a new FM 3-90 example on the start page, showing a defending force organized into a forward security area, a main battle area and a support area.

### Improvements

- **Paste here** on a copied Layer now centers the new Layer on the point you right-clicked, as dropping a Layer on the map does. Ordinary Paste and paste at the view center still keep the Layer exactly where it was.

### Fixes

- Point symbols in image exports are drawn where they stand on the map. Previously they were shifted toward their top.

## 1.25.0 - 2026-10-31

### New

- **Single envelopment** demo: a new FM 3-90 example on the start page, showing a force attacking along one flank of an enemy force.

### Improvements

- **Export as ORBAT Mapper scenario…** has more control over units, now grouped under **Units**: turn off **Export units** to export only control measures and shapes, turn off **Rotate units** to keep every unit upright, and turn off **Label units without T** so units made from symbols without a designation show no label in ORBAT Mapper, as on the map.
- **Copy to clipboard** in the ORBAT Mapper export keeps the dialog open, so you can copy again with other choices or also save the file.
- A globe button next to the compass switches between the flat map and the globe view.

### Under the hood

- Updated MapLibre GL JS to 6.16.

## 1.24.0 - 2026-10-29

### New

- **Export as ORBAT Mapper scenario…** in the File menu and command palette saves the current Page as an ORBAT Mapper scenario file, or copies it to the clipboard for ORBAT Mapper's **Paste from clipboard**. Each ORBAT becomes a side, with its units placed where their Linked Symbols stand and their overrides kept; a unit's other symbols come along as point symbols. Choose the start time, time zone, ORBATs and Layers to include, whether to leave out hidden content, and whether symbols not linked to a Unit become units of the side of their identity. Each Layer becomes an overlay of control measures and shapes, and importing the file back into TacTrace offers to reuse the ORBATs the Map already holds.

### Fixes

- Units imported from an ORBAT Mapper scenario now keep their rotation. Previously a rotated unit came in turned the wrong amount.

## 1.23.0 - 2026-10-29

### New

- **ORBATs**: keep orders of battle in the Map and place their units as symbols. The new **ORBAT** tab in the Workspace Sidebar creates ORBATs and shows each as a tree of Groups and Units that you can reorder by drag and drop and edit on a Unit's own page: name, short name, symbol, labels, reinforced/reduced status and fill color. On a phone the ORBAT opens as a drawer from **More tools** in the toolbar. Its **This Page** / **Whole Map** toggle shows the ORBATs this Page uses or every ORBAT in the Map.
- Drag a Unit from the ORBAT tab onto the map to place a Linked Symbol whose symbol code, name, designation and labels follow the Unit as you edit it. **Place with subordinates** places a Unit together with the Units under it, and **Fit to unit** zooms to where a Unit is placed. A Unit may be placed any number of times, on any Page.
- A Linked Symbol's **Details Panel** shows its Unit as a card with **Edit in ORBAT**, which opens the Unit's page in the ORBAT tab or drawer, and **Detach**, which removes the link and keeps exactly what the symbol shows. Selecting a Linked Symbol reveals and highlights its Unit in the ORBAT tab. A Unit is edited only in the ORBAT, and its labels in the **Text amplifiers** dialog.
- A Linked Symbol can override its Unit's status, task force and fill color in the **Overrides** block under the card, which adds one from **Override…** and shows each with the Unit's value and a reset. Its T, M, F, T2, G and H labels are overridden in the **Text amplifiers** dialog, each marked while it follows the Unit, with **Revert to unit** and **Revert all to unit**; an empty label override shows no label. Batch edit sets the same overrides across a selection.
- A Linked Symbol takes its Unit's fill color, else its Group's, else its ORBAT's, and the tree draws each Unit in that color.
- Drag a Unit or Group into another ORBAT to move it there, and its Linked Symbols on every Page follow. Drag plain symbols from the Details Panel onto an ORBAT to turn each into a new Unit, or onto the empty ORBAT tab to start a new ORBAT from them. A symbol without a designation stays without one once linked; turn on **No designation on symbols** on a Unit's page to keep any Unit's symbols unlabelled, as ORBAT Mapper does with an empty unique designation.
- On a phone or tablet, where there is no drag and drop, **Add to ORBAT…** in the Details Panel, the map's right-click menu and **More actions** makes the selected plain symbols wait in the ORBAT tab; tap a row to add them under it, **Add here** on an ORBAT to add them at its root, or the empty tab to start a new ORBAT. A tap on a Unit row only selects it; **Place on map** in the row menu arms it.
- Drag a Unit onto the map in another TacTrace window to place it there, linked when that Map holds the same ORBAT and unlinked otherwise. Drag a Unit or Group onto another window's ORBAT tab to copy it there with everything below it.
- The ORBAT tree's menus **Duplicate** a Unit, alone or with its subordinates, or a Group, and **Expand all** / **Collapse all** a branch or a whole ORBAT. Ctrl/Cmd-click and Shift-click select several rows to duplicate, delete, copy or drag together, Ctrl/Cmd-drag copies rows instead of moving them, and **Copy** / **Paste** (or Ctrl/Cmd+C/V) copy Units and Groups between ORBATs and windows. Dropping several selected Units on the map stacks them at the drop point.
- **Export…** in an ORBAT's menu saves it to its own file, **Export…** in the ORBAT tab's menu saves every ORBAT on show into one file, and **Import ORBAT file…** loads one into the Map, offering to reuse an ORBAT the Map already holds. Pick another Map's `.tactrace` file there to bring in every ORBAT it holds, without opening that Map. ORBAT Mapper scenario import brings in each side as an ORBAT with its groups, colors and labels: choose **ORBAT with Linked Symbols** to place its units too, or **ORBAT only**.
- **Import Data…** and dropping a file on the map also read an ORBAT exported from Battle Staff Tools (Spatial Illusions), including the ORBATs its Odin and SitaWare converters produce. It becomes a new ORBAT with the file's hierarchy, designations, labels, reinforced/reduced status and fill colors, and a stacked unit becomes that many Units.
- Deleting a Page that uses ORBATs asks what to do with them. Deleting a Unit, or removing an ORBAT from a Page, detaches its Linked Symbols instead of deleting them. ORBAT edits are undoable, and Linked Symbols survive copy and paste.
- **Highlight**: point the reader at a symbol, an axis of advance or an objective area, such as the main effort, in a fixed orange. It looks the same on every device and basemap and fades with the graphic's opacity.
- A highlighted symbol gets an orange glow around it, which takes the place of its Halo. Its labels keep their usual outline.
- A highlighted control measure or generic graphic gets a wider orange line beneath its stroke with a soft orange glow around it. An area is traced along its outline only, so its fill is unchanged, and a graphic with a transparent stroke is still traced.
- Turn Highlight on with the **Highlight** switch in the **Details Panel** (and in Quick Properties for symbols), the **Highlight** item in the map's right-click menu, or across a selection in batch edit.
- Highlights are saved in the Map. Favorites and Recents don't capture them, and a symbol linked to an ORBAT unit keeps its own.
- PNG, map-sheet PDF and KMZ exports draw Highlights. In map-sheet PDF and KMZ exports a symbol's glow is a little tighter than on the map.

### Improvements

- The **Includes** row in batch edit also has a chip for each Standard Identity in the selection, such as Friend or Hostile, so you can take, say, every hostile item out of the selection. Identity and kind chips combine, and the kind chips now show monochrome samples.
- Selecting several items now pans the map so they all clear the **Details Panel**, as a single selection already did.
- Halos are now a setting on this device instead of a switch on each symbol. **Settings → Halo** offers **Off**, **On** and **Auto**, the default, which draws a Halo on every symbol on dark and satellite basemaps and none on light or blank ones. The **Hard** and **Soft** styles are in the same menu. The Halo switch is gone from the Details Panel, Quick Properties and batch edit; older Maps with Halos switched on open as before, and the per-symbol Halo is no longer saved.
- A **Soft** Halo style draws a blurred glow around each symbol instead of the crisp **Hard** outline, with settings for its blur, spread, opacity, edge and color, and a thin outline of its own for labels.
- PNG and map-sheet PDF exports draw Halos as the map shows them. KMZ exports always draw Halos, so their **Add halos to all symbols** option is gone.

## 1.22.2 - 2026-10-24

### Improvements

- **New Map** now starts at the center and zoom of the last Map you worked in on this device, including from the start page. Exploring the Demo does not change it, and the first time you open TacTrace it still starts at the default view. A **New Page** starts at the current view.
- **Pin settings** has a **Size by echelon** switch. With it on, **Symbol size** is the size of a Battalion pin, and each By echelon symbol's pin is drawn at its echelon's ratio of that from the map's **Echelon sizes** table; Custom symbols keep the shared pin size. Image exports draw the same sizes.
- The **Echelon sizes** dialog has a **Symbols on this Page** section with a button that switches every unlocked symbol still at a Custom size to By echelon in one undoable step, without selecting them first.
- When a multi-selection mixes kinds of items, the **All** tab in batch edit ends with links to each kind's own tab, where settings such as **Size source** are.

### Fixes

- **Slope mobility**, **Landing sites** and **Landforms** are now offered for every area control measure, including those drawn only as lines, such as battle positions, strong points, Contain, Retain, Occupy, Secure, area and mobile defense, UXO areas and search areas. They cover the ground the graphic covers, not its teeth, arrows or other decoration.
- **Sightlines** are drawn under units shown as pins, so a line no longer crosses out the pin it ends at.

## 1.22.1 - 2026-10-23

### Improvements

- When a multi-selection mixes units, point control measures, control measures, images or annotations, the **Details Panel** has an **Includes** row with a chip for each, showing a sample symbol and how many are selected. Switch a chip off to take those items out of the selection, so Delete, Duplicate, Lock, Hide, the other commands in the panel's bottom row, and dragging the group leave them alone; switch it back on to select the same items again. Changing the selection any other way forgets the excluded items.

## 1.22.0 - 2026-10-23

### New

- **Size by echelon**: a symbol's **Size source** can now be **By echelon** instead of **Custom**, so it takes its size from the map's table of echelon sizes, from Team at 18 px up to Command at 60 px, and follows that table when its echelon or the table changes. Switch it with the **Custom | By echelon** toggle above the size control in the **Details Panel** and in batch edit. The **Echelon sizes** dialog, opened from **Settings**, the **Details Panel** or batch edit, edits each echelon's size in px or as a ratio, shows the sizes side by side at true size, sets the smallest size any echelon gets, and can make new placed and imported symbols start By echelon. The table is saved with the map, and a change to it is one undo step.

### Improvements

- **Reset size** now resets By echelon symbols to their echelon's size, so a set of units selected together come out at one scale, and it also works on a single selected symbol. A menu beside it resets at a map scale from 1:10,000 to 1:250,000 instead of the current view, so symbols sized in different sessions match and print at their table size at that scale. For a ground-scaled By echelon symbol, the **Details Panel** shows the size it draws at now, its full size, and the map scale it is full size at; batch edit says when the selected symbols are full size at different scales.
- **Reset size** and **Reset offset** now have their own icons instead of sharing one.

### Fixes

- The **m**/**px** switch beside a size in the **Details Panel** now clearly shows which unit is on in dark mode. Previously the selected unit was barely darker than the other.

## 1.21.0 - 2026-10-22

### New

- **Sightlines**: a terrain analysis on a point symbol that draws a line to every other symbol on the map within its reach, green where the ground leaves it clear and red where it blocks it, with an × on the crest that masks it. The analysis card lists each target with its distance and its clearance: how far above or below the sight line it stands. Set the observer and target heights, the reach, and which standard identities (and point control measures) it looks for. Lines follow the symbols as you drag them, a dragged observer can snap to the highest or lowest ground near the pointer as a viewshed's does, and hovering a target in the card outlines it on the map. The settings are saved with the map.

### Improvements

- An analysis's settings in the **Analysis** tab now open right beside its card. Previously they could open past the **Details Panel**, far from the card.

## 1.20.1 - 2026-10-22

### Improvements

- The **Tracked** profile in **Slope mobility** now marks slopes above 45% NO-GO, matching the severely restricted class for mechanized and armored forces in ATP 2-01.3 (Table B-2). Previously it used 60%. Maps saved with the old threshold keep it.

### Fixes

- A control measure dragged onto the map from **Graphics** or **Favorites** now shows its label at the normal size. Previously the label was too small to see until you resized the graphic, and the next one of that kind you drew had the same tiny label.

## 1.20.0 - 2026-10-22

### Improvements

- Control measures with labels now have a **Label size** control in the **Details Panel**, in batch edit and in the mobile **Appearance** popover.
- Selecting an item that the opening **Details Panel** would cover now pans the map, without zooming, until the item is clear of the panel.
- The **Details Panel** for a multi-selection leaves more room for its settings. Its bottom row is now a single row: Duplicate, Delete, Lock, Hide, **Reset size**, and a **More actions** menu with **Stacking order**, **Reset offset** and **Reset label positions**. **Opacity** sits with the other appearance settings.
- The **Details Panel** for a multi-selection no longer repeats "N of M selected" under every setting. A setting shows a small count, such as **6 of 13**, only when it doesn't apply to everything selected; hover it to see why. A switch whose items disagree now rests in the middle instead of looking off, and switches and choice rows mark disagreement with a **Mixed** badge. A slider whose items disagree shows no position until you set one.
- When a multi-selection mixes symbols, control measures and images, the **Details Panel** has a tab for each kind after **All**. **All** shows only the settings every selected item shares; a kind's tab shows that kind's full settings, and changes there apply to that kind only. The tabs stay in view while you scroll.
- The **Details Panel** for a single symbol or control measure leaves more room for its settings. Its bottom row is now a single row: Favorite, Duplicate, Delete, Lock, Hide, and a **More actions** menu with **Stacking order**. **Opacity** and **Terrain** now scroll with the other settings.
- The **Details Panel** for a single symbol or control measure now names its settings as the multi-selection panel does: **Frame visible** and **Fill visible** (in that order), **Symbol fill color**, **Adaptive monochrome**, and **Stroke color** or **Text color**.

### Fixes

- In the **Details Panel** for a multi-selection, each size now shows the unit it is actually in, and its m/px switch changes only that size. Previously a size in meters could show as px, a typed size could apply as meters to some graphics and as pixels to others, and switching one size's unit switched every size. When the selected items use different units for the same size, it gets one row per unit, labelled **(m)** or **(px)**.
- Hiding a control measure or image from the **Details Panel** now keeps the panel open on it, so you can show it again. Previously the panel closed. The same now holds when you hide every item in a multi-selection: its bottom row stays, and its eye button shows them again.
- Selecting another item now opens its **Details Panel** settings at the top. Previously they stayed scrolled to where the last item's were.
- A size slider in the **Details Panel** now always reaches the size it shows. Previously a size in meters could fall outside the slider's range at the current zoom, leaving the handle at one end while the field showed a different value.
- **Export image** now includes the terrain analyses shown on the map: viewshed, slope mobility, landing sites and landform shading, with their outlines, and the viewshed observer dots and range rings. Previously the exported image left them out.

## 1.19.4 - 2026-10-20

### Improvements

- The **Analysis Deck** has a **Snap area** button when the item has a viewshed. It sets how far from the pointer a dragged observer looks for high or low ground.
- The **Analysis** tab has an **Options** menu beside **Collapse all**, with **Smooth analysis edges** and **Viewshed snap area**. Previously these were only in **Settings › Terrain**.
- Labels on ground-scaled graphics now keep shrinking as you zoom out, then fade out and hide, instead of stopping at a minimum size and spilling outside their area.
- Area labels on screen-scaled control measures now shrink to fit inside their area as you zoom out, then fade out.

### Fixes

- With **Optimize map detail** on, labels in an image export now match their size on the map. Previously labels came out smaller than on screen.
- The OBJ HOVER and ASLT POS labels in the **FM 3-90 Tactics** demo now fit inside their areas.

### Under the hood

- Updated the tactical graphics engine to 0.18.

## 1.19.3 - 2026-10-20

### Improvements

- Type an exact size into the **Size** field above the size slider, in the unit shown (**m** or **px**). Typed sizes can go past the slider's 96 px, up to 512 px. The field also appears for other size sliders, such as a control measure's radius.

## 1.19.2 - 2026-10-20

### Fixes

- Switching a symbol's size from **m** to **px** now takes effect right away. Previously the symbol kept shrinking as you zoomed out, and resizing it with its transform box didn't change the symbol, until you switched page and back.

## 1.19.1 - 2026-10-19

### Improvements

- Terrain analyses are now saved with the map. Viewsheds, elevation profiles, slope mobility, landing sites and landforms, along with their settings, come back when you reopen the map. They are also copied when you paste or duplicate an item, layer or page. Starting, changing and closing an analysis can be undone. Showing or hiding one doesn't count as a change to the map.
- If the elevation data goes away, terrain analyses now wait for it to come back instead of closing. Each analysis card shows which elevation data it uses.
- The **Basemap** picker has an **Open PMTiles…** button for opening a PMTiles archive from your device.

### Fixes

- Notifications now follow dark mode. Previously their description text was dark grey on a dark background, which was hard to read.

## 1.19.0 - 2026-10-19

### New

- **Landforms**: shade the ground inside an area by its form: high ground (peaks, ridges, spurs) in brown, saddles in magenta, low ground (hollows, valleys, pits) in blue. Add it from the **Terrain** section of the **Details Panel** or the **Analysis** tab. **Lookup distance** sets the scale, from knolls to hills.

### Improvements

- Turn off **Smooth analysis edges** under **Settings → Terrain** to draw terrain analyses as crisp cells when zoomed in.
- Terrain analysis settings have help buttons explaining each setting.
- Observation post symbols can now take a **Fill color**.
- The **Viewshed** settings show **Detail** and the observer pin directly, no longer folded away.

## 1.18.0 - 2026-10-18

### New

- **Slope mobility**: shade the ground inside an area GO, SLOW-GO or NO-GO by slope. Turn it on in the **Terrain** section of the **Details Panel** and pick a **Wheeled**, **Tracked** or **Dismounted** profile, or set your own thresholds. The panel shows each class's share of the area. It considers slope only, not vegetation, soil, water or built-up areas.
- **Landing sites**: shade the ground inside an area where a helicopter can land, given a landing-point diameter and maximum slope (**Light**, **Medium** or **Heavy** profiles, or your own). The five largest sites are numbered on the map and listed in the panel; click one to centre on it. It sees slope only, not trees, wires or obstacles, so check the sites on imagery.
- **Analysis** tab: one card per item with its running terrain analyses, where you can hide, change or close each one and add more with **+**. **Profile comparison** overlays two or more elevation profiles, and **Combined coverage** shows the ground any viewshed sees. Open it from the measurement menu or with **Open in Analysis** in the **Details Panel**; on a phone it opens as a bottom sheet.

### Improvements

- Every **Viewshed** now runs on an item: click a symbol with the **Viewshed** tool, or drag on open ground to draw a circle with a viewshed. Circles can have a viewshed like Sectors, and a Sector's **Range fan** is now called **Viewshed**. Standalone viewsheds and **Keep as Item** are gone.
- Viewshed settings now live on the item's card in the **Analysis** tab, and the **Viewshed** deck is replaced by a bar at the foot of the map showing the selected item's terrain analyses. **Viewshed snap area** moved to **Settings → Terrain**.
- Dragging a symbol, Sector or circle with a viewshed redraws it as it moves and snaps to the highest or lowest ground (hold Alt, or Alt+Shift for the lowest).
- Several elevation profiles can be open at once, any terrain analysis can be hidden without closing it, and undoing an item's delete restores its analyses.
- Analysis cards show the cell size and warn when it is too coarse.
- On a phone, the **Terrain** section shows in an item's details, and the analysis bar scrolls sideways.
- The **Graphics** tab has a **Generic** filter for lines, arrows, rectangles, circles, Sectors and the like.

### Fixes

- Zooming to a circle now shows all of it, and zooming to a symbol with a viewshed frames the whole viewshed.
- On a touch screen, dragging a small symbol now moves it instead of scaling it.

## 1.17.4 - 2026-10-16

### Improvements

- The **Viewshed** observer can snap to a summit or a pit while you drag it. Turn it on with the **Snap to the highest ground** or **Snap to the lowest ground** button on the **Viewshed** deck, and press it again to turn it off. Or hold Alt during a drag to snap that drag to the highest ground (Alt+Shift for the lowest). **Snap area** in the **Viewshed** settings sets how far around the pointer it searches, from 8 to 96 screen pixels. A ring shows the ground searched, and the ground height shows under the observer while you drag.
- The **Viewshed** settings are more compact: observer height, target height and reach each fit on one row, and detail, snap area and the pin are folded away under a disclosure.
- The **Viewshed** settings button shows each value with an icon, names it on hover, and includes the cell size the viewshed was computed at. Clicking the cell size opens the settings at the detail level.
- The **Terrain** toggle is now on the map on phones and small screens too.

## 1.17.3 - 2026-10-15

### Improvements

- The **Measurement** button in the toolbar is now a split button, like **Annotations** and **Presentation tools**: the main half starts the measurement you used last (**Distance**, **Area** or **Viewshed**), and the arrow opens the menu. The **R** hotkey also starts the last-used measurement, **Distance** by default. Previously the button only opened the menu, and **R** started nothing.
- The **Viewshed** observer height can be **Above ground** or **Above sea level**, so a drone or aircraft keeps its altitude wherever you move it. Its pin stands at that altitude and reads e.g. "600 m ASL".
- **Measure the range from the eye** in the **Viewshed** settings treats the radius as slant range, the way a sensor or radio reaches. Ground beyond that range still blocks the view behind it. A **Range fan**'s minimum range is still measured along the ground.

### Fixes

- When several control measures are selected, the selection box now follows them as you pan the map. Previously it stayed where it was on screen unless the selection also included a unit ([#1](https://github.com/orbat-mapper/tactrace-public/issues/1)).
- Pressing Escape with several items selected now clears the selection. Previously the selection box disappeared but the **Details Panel** stayed open, still showing the items as selected.

## 1.17.2 - 2026-10-15

### Improvements

- **Hellfire** is now off by default. Turn it on with **Settings → Advanced → Enable Hellfire**, where its **On impact** choice now lives too. Until then it is left out of the presentation tools, the Orbit demo hint and the keyboard shortcuts list.
- MilX symbols that TacTrace has no icon for now import as a bare frame. Previously they were skipped.
- TacTrace starts faster: the **Viewshed** loads the first time you use it.

### Under the hood

- Updated dependencies, including MapLibre GL JS 6.14.

## 1.17.1 - 2026-10-13

### Improvements

- **Viewshed** (experimental): place several observers at once, one per click. Their coverage is combined so you can see which ground is seen by many, few or none, or you can show each one separately.
- **Dead ground** in the **Viewshed** highlights in red the ground no observer can see.
- The **Viewshed** deck is more compact: its settings now open from a single button.
- Several Sectors can show their **Range fan** (experimental) at the same time.
- Sectors can be rotated with a handle, and open toward the cursor as you draw them.

## 1.17.0 - 2026-10-12

### New

- **Range fan** (experimental): a selected Sector offers **Range fan** in the **Details Panel**'s **Terrain** section. It shows the viewshed from the Sector's anchor, cut to its arc and its inner and outer ranges, so you see only the ground a weapon or sensor can actually see within its sector of fire. Terrain outside the fan still blocks the view into it. The fan follows the Sector while you edit it and closes when the Sector is deleted.
- **Masking height** in the **Viewshed**: switch the deck from the visible ground to how high a target must rise to be seen, in bands from 0 to 500 m and above, with a legend above the deck.

### Improvements

- The **Viewshed** reaches up to 200 km, with detail levels from **Draft** to **Extreme**. A spinner shows while it computes, and the deck no longer shifts as results arrive.
- The **Viewshed** observer can stand as a pin at eye height, which is easier to see on a tilted map.
- Dragging the **Viewshed** observer over 3D terrain is smoother, and the shading keeps up with the pointer. The outline is drawn once you let go.
- The **Elevation profile** of a control measure now follows the line while you edit it. Previously it updated only once the edit ended.

## 1.16.0 - 2026-10-11

### New

- **Viewshed** (experimental): a terrain tool (hotkey **W**, in the **Measurement** menu) that shows what can be seen from a point. Click the map to place an observer, and the ground visible from there within a radius is shaded and outlined. Drag the observer to move it, and choose **Standard**, **Fine** or **Max** detail; the deck shows the resulting cell size. It needs elevation data, and nothing is saved to the Map File.
- **Elevation profile** (experimental): show the ground elevation along a kept distance measurement or a line control measure as a chart, with a marker on the line that follows the chart. Turn it on with **Elevation profile** in the **Details Panel** or in the measurement deck. Nothing is saved to the Map File.

### Fixes

- PMTiles basemaps and elevation archives work again in the single-file download. Previously they never rendered when the file was opened from disk.

## 1.15.0 - 2026-10-11

### New

- **Hellfire**: a presentation tool (hotkey **F**) next to the laser pointer and the Orbit demo. Click the map to fire a Hellfire missile, or Shift+click while orbiting. Choose what happens to Icon-based Symbols caught in the blast under **Settings → Hellfire → On impact**: nothing, hide them, delete them, or set their status to destroyed. The impact is one step you can undo, and Locked symbols are spared.

### Improvements

- Rows in the **Layers** panel now show a preview of each item: Icon-based Symbols show their symbol, and control measures show a small drawing of their kind.
- ORBAT Mapper scenario import accepts scenarios in format 3.7.0 without the newer-format warning, and brings in their point control measures, such as checkpoints, as Icon-based Symbols with their size, rotation and text.
- Imported units are hidden or locked only when they or their side group are, as in current ORBAT Mapper. Previously a hidden or locked unit also hid or locked its subordinates.
- The Orbit demo shows a short hint when it starts, and the keyboard shortcuts list includes Shift+click to fire Hellfire.

### Fixes

- Control measures imported from ORBAT Mapper with a size in meters now keep that size. Previously they came in sized in pixels instead.

### Under the hood

- Updated dependencies, including MapLibre GL JS 6.13.

## 1.14.0 - 2026-10-06

### New

- **Offline terrain**: 3D terrain and hillshading can now read elevation data from an elevation archive, a PMTiles archive of elevation tiles such as an extract of Mapterhorn. Choose **Terrain → Open elevation archive…**, drop the archive on the map and choose **Use for terrain**, or add an archive's address in **PMTiles basemaps…** with **Elevation archive** checked. The archive replaces the online elevation data while it is in use, and supported browsers reopen it next time.

### Improvements

- The single-file download no longer reads elevation data from the internet by itself. Its terrain button offers a choice between online elevation data and an elevation archive, and remembers it.
- While drawing a control measure, the **Details Panel** now also offers **Filled**, **Echelon**, **Mine type** and **Open** where the measure has them, so you can set them before placing any points.
- The **Filled**, **Echelon** and **Mine type** you last chose carry over to the next control measure you draw, like the **Smooth** and **Arrowhead style** choices. A measure that doesn't offer the remembered choice starts with its own default instead.
- Picking a different control measure while drawing now switches to it straight away, discarding the unfinished one. Previously the pick was ignored until you finished or cancelled the drawing.
- ORBAT Mapper scenario import accepts scenarios from the current ORBAT Mapper (format 3.5.0 and 3.6.0). Scenarios from an even newer version are still imported, with a warning that some content may be missing or imported incorrectly.
- Imported range rings respect ORBAT Mapper's range ring visibility: rings in a hidden range ring group, and rings hidden with ORBAT Mapper's options to hide all or ungrouped range rings, come in hidden.

### Fixes

- Classic Arrows in ORBAT Mapper scenarios saved before format 3.5.0 now import pointing the right way. Previously they came in back to front.

## 1.13.0 - 2026-10-03

### New

- **MilX import**: open or drop map.army MilX layer files (`.milxly` and `.milxlyz`) through **Import Data**, onto the map, or on the start page. Tactical symbols come in with their symbology, and free-format lines, areas, Bézier curves, rectangles, circles and text labels become editable Generic Graphics with their colors, fill and designation. A symbol size slider with a ground/screen toggle sets how big imported symbols are, and graphics TacTrace has no equivalent for are listed instead of being silently dropped.

### Improvements

- **Bézier smoothing** for Generic Graphic lines and areas and for the Classic Arrow shaft: alongside **Curve**, the **Smooth** options now offer **Bézier**, which shapes the line from its points as a control frame instead of passing through every point.
- Generic Graphics (line, area, rectangle, circle, sector) and the Classic Arrow can carry a designation (T) label. Areas center it inside the shape; lines and arrows place it above the middle, reading along the line. Drag it to move it, and use the label size control to resize it.
- Classic Arrow heads keep the same size whatever the length of the arrow. Drag the new handle on the head's corner to change its length and width, or Alt+click it to restore the default size.
- When drawing a **Classic Arrow**, the first click now places the arrow tip, as it does for the other arrows. Classic Arrows in existing Maps are updated when opened and keep pointing the same way. Maps saved by this version can't be opened in older versions of TacTrace.
- Right-to-left map labels (such as Arabic and Hebrew) are now drawn by the map itself instead of a separate plugin, so nothing extra is downloaded for them. Labels in complex scripts such as Devanagari and Khmer are now also drawn correctly.
- Opening Maps and importing files with many tactical graphics is faster.
- The **Annotations** menu now offers **Arrow**, which draws a Classic Arrow. While drawing a Classic Arrow or Block Arrow, the **Details Panel** shows **Arrowhead style**, so you can pick the head before placing any points.
- The **Smooth** style (**Curve**, **Bézier** or **Rounded**) and the **Arrowhead style** you last chose carry over to the next graphic you draw, whether you chose them while drawing or while editing an existing graphic. A graphic that doesn't offer the remembered style starts with its own default instead.
- Turning on terrain with the map's terrain button tilts a top-down view so the relief is visible, and turning it off levels the camera again.

### Fixes

- The orbit demo keeps the camera at a steady height over hilly terrain. Previously it rose and fell with the ground under the map center.

## 1.12.1 - 2026-09-30

### Improvements

- ORBAT Mapper scenario import can bring in unit range rings: turn on **Include unit range rings** to add each unit's rings as circles, styled as they are in ORBAT Mapper.
- Pins scale better with the map. **Pin settings** has two new switches, **Shrink when zoomed out** and **Perspective sizing**, with sliders to tune them and a readout of the pin size at the current zoom. Both are on by default and never make a pin larger than its chosen symbol size.
- Orbit demo resumes turning sooner after you zoom in or out.

## 1.12.0 - 2026-09-30

### New

- **ORBAT Mapper scenario import**: open, drop or paste an ORBAT Mapper scenario (format 3.0.0 to 3.4.0) to bring it in as editable Layers. Pick a snapshot time or event, choose which sides and content to include, preview what will be imported, and place it on the **Active Page**, a **New Page** or a **New Map**. On the start page, **Import ORBAT Mapper scenario** opens it as a new Map, and you can also drop or paste a scenario there.

## 1.11.0 - 2026-09-28

### New

- **Replace icon**: the **Details Panel** and the mobile **Symbology** popover have a **Replace icon** button beside **Text amplifiers**. It opens the symbol library seeded with the selected symbol, and **Place** becomes **Replace**, swapping in the icon you pick. Picking an icon from another symbol set drops the modifiers and amplifiers that set can't show.

### Improvements

- **Favorites** in the symbol library now show your own favorites, one section per group, in place of the placeholder My Symbols collection. Favorite symbols select into the **Selected symbol** panel like Standard Symbols, and favorite control measures arm a draw like the **Control Measures** cards.
- The symbol library works better on phones. Cards are more compact (4, 3 or 2 columns for small, medium and large), and the selected-symbol panel is a resizable bottom sheet that opens as a one-row summary with **Place**. The jump buttons moved into a menu beside the symbol-set dropdown, so the search field keeps its width. Previously the cards fell to a single column and the panel could cover up to 60% of the screen.

## 1.10.0 - 2026-09-27

### New

- **Drag between tabs and windows**: drag an Item or Layer row from the **Layers Panel** into another TacTrace tab or window to drop a copy there. Items dropped on the map land centered on the drop point in the Active Layer; dropped on a Layer row they go into that Layer at their own location. A dropped Layer lands on top as the Active Layer. The original stays where it was, and the drop is one undo step. Like Paste, this works between tabs and windows of the same browser.
- **New control measures**: the Interdict mission task, drawn from a single centre point; the Bomb Area, Smoke, and Series or Group of Targets fire areas; the Unexploded Explosive Ordnance (UXO) Area; Ford Easy and Ford Difficult, drawn with three points where the third sets the width; and the Lane, Ferry and Raft Site protection lines.

### Improvements

- The desktop toolbar fits narrow map areas better. It stays centred while there is room and shifts over when there isn't, and if it still doesn't fit, **Measurement**, the laser pointer and orbit demo, and **Library** move into a **More tools** menu, as on phones. Previously the toolbar scrolled sideways as soon as the map area narrowed.
- With the **Details Panel** docked on the right, the map controls (compass, basemaps, place search and terrain) now stack beside the panel's edge. Previously they spread along the top of the map, where they could overlap the toolbar.

### Fixes

- The **Measurement** button in the desktop toolbar now shows as pressed while measuring.

### Under the hood

- Dependencies updated, including control-measures 0.30.0.

## 1.9.1 - 2026-09-26

### Fixes

- Curved attack arrows now join the arrowhead cleanly. Previously the shaft could meet the head with a visible kink or gap.

### Under the hood

- control-measures updated to 0.29.1.

## 1.9.0 - 2026-09-26

### New

- **Variable-width arrows**: turn on **Width grips** in the **Details Panel** or the mobile toolbar to drag an arrow's width at each vertex. Alt+click a grip to reset it, or use **Reset arrow widths** to reset them all.

### Improvements

- Measures that support different smoothing styles now offer **Rounded** and **Curve** toggles in place of the single **Smooth** toggle.
- **About TacTrace** now links to the release notes, a page for reporting bugs and requesting features, and a contact email.

### Under the hood

- Dependencies updated, including control-measures 0.29.0 and tactical-draw 0.11.0.

## 1.8.0 - 2026-09-26

### New

- **Roadblocks, craters and blown bridges**: four new protection measures: Planned, Explosives (safe), Explosives (armed but passable), and Roadblock complete. Draw them with three points; the third sets the width.
- **Keep a copy**: exploring an example no longer saves a copy to **Maps on this device** on your first change. Your edits stay in the example until you choose **Keep a copy** (in the menu pill, the File menu, or the command palette), save a Map File, or rename the Map. Leaving an example with unkept edits asks first; tick **Do not show this warning again** to stop it, and turn it back on with **Warn before discarding example changes** in Preferences.

### Improvements

- The start page and **About TacTrace** show which version of TacTrace you are running, with a link to its release notes.
- Every Map now opens on the **Layers** tab of the sidebar.
- Focus and selection highlights in the Maps list, the Examples gallery, the editing toolbar and the PMTiles archives dialog are no longer cut off at the edges.

### Fixes

- A Map whose saved view had become invalid now opens at the default view. Previously it could be listed as unavailable or fail to show the map.

### Under the hood

- Dependencies updated, including control-measures 0.28.0, tactical-draw 0.10.2, and maplibre-gl 6.11.2.

## 1.7.1 - 2026-09-25

Changes since 1.6.0.

### New

- **Paste at view center** (Alt+Shift+V, also in the Edit menu): pastes copied items in the middle of the current view. Turn on **Always paste at view center** to make every paste do this.
- **Paste here**: a new item in the map's right-click menu that pastes copied items centered on the point you clicked. Pasted items keep their size and orientation on the ground.
- **Orbit demo mode**: a presentation tool (hotkey **O**) that slowly circles the camera around a point on the map. Click the map to choose a new center.
- **Presentation tools menu**: the laser pointer and orbit demo share a split button in the desktop toolbar. The main button re-arms whichever of the two you used last.
- **Terrain and hillshade control**: a new map control on desktop turns terrain and hillshade on and off together.
- **Pin settings**: adjust pin height, width, color and halo, and symbol size and halo, for the experimental pin rendering modes. Symbol rendering options are also in the map's right-click menu.

### Improvements

- Settings menus are reorganized: snapping and measurement options are grouped together, and terrain and symbol rendering have their own menus.
- Click a map card in the map library to open that map.
- The start page is now in the main menu.
- When the Details Panel is docked on the right, the map controls line up in a row so they don't run into the panel.
- The map compass has a dark-mode style.
- Terrain menus use a mountain icon.
- Hover highlights respond faster when terrain is on.
- Box selection picks pins where they are drawn, including raised pins.
- Self-hosted installations can list the terrain source's tile URLs directly in the configuration file instead of a TileJSON URL.

### Fixes

- Pasting, and dragging Layers Panel rows or Favorite measures onto the map, no longer distorts graphics when the map is tilted or terrain is on.
- Dropping a Favorite measure beside the globe or above the horizon is refused instead of landing on the horizon.
- Labels you have dragged into place now move with their graphic when you drag Layers Panel rows onto the map or duplicate a measure. Previously they stayed at the original spot.
- Image exports now include pin symbols. Previously pins exported as ordinary symbols.
- Pins in 3× and 4× image exports are drawn at full resolution instead of being capped at 2×.
- The active tool in the desktop toolbar is clearly highlighted again. In light mode the highlight had become almost white.
- The maximum map tilt is back to 60° (it was 85° in 1.6.0) because steeper tilts made the map slow.

### Under the hood

- Dependencies updated, including tactical-draw 0.10.1, the tactical-draw MapLibre adapter 0.7.0, and maplibre-gl 6.11.1.
