Welcome to the ScribusGenerator wiki!

Don't hesitate to contribute with your favorite examples in the gallery, templates and command-line tricks.

## International
Introductions to Scribus Generator are available in other languages (feel free to contribute to this list!)

* in German: [Anleitung: Scribus-Layouts automatisch aus CSV-Datei füllen](https://www.tutonaut.de/anleitung-scribus-layouts-automatisch-aus-csv-datei-fuellen)
* In Spanish: [Scribus Generator: Mail Merge con Scribus](https://javiersam.blogspot.com/2011/12/scribus-generator-mail-merge-con.html)

## Gallery of examples (& some templates)

### Yearbook
A traditional student photo yearbook template created by [heat4212](https://github.com/heat4212).

It is available as [simple SLA template](https://github.com/berteh/ScribusGenerator/files/1885893/Yearbook_template.zip) (zip of 5,5kb), or [full example](https://github.com/berteh/ScribusGenerator/files/1887735/YearbookPortraitsTemplate.zip) with CSV data and random names and pictures (zip of 3Mb)

_Kindly note the syntax of the multiple entry token changed after this example was released. You thus need to replace `%VAR_NEXT-RECORD%` with to `%SG_NEXT-RECORD%`. [More info here](https://github.com/berteh/ScribusGenerator#changes-in-next-record-syntax)._

[<img src="https://user-images.githubusercontent.com/24929631/38470663-2d45f890-3b1b-11e8-8329-f3363e4bbd17.PNG" alt="Illustration: Sample Yearbook, by @heat4212" width="200px">](https://user-images.githubusercontent.com/24929631/38470663-2d45f890-3b1b-11e8-8329-f3363e4bbd17.PNG)

The feature to include several data records on a single page (or document) works great but is error prone, please read (and improve) our dedicated wiki page: https://github.com/berteh/ScribusGenerator/wiki/How-to-use-%25SG_NEXT-RECORD%25

[Similar idea with alternating layout](https://github.com/berteh/ScribusGenerator/wiki/How-to-use-%25SG_NEXT-RECORD%25) for an adresses sheet:

<a href="http://i.imgur.com/8yRVWOE.png">
  <img src="http://imgur.com/8yRVWOEl.png" />
</a>

### Serious Game Cards Deck
The Resilience Design Cards illustrate 30 sustainable innovation principles to guide Small and Medium Enterprises. These 30 double sided pdf cards have been generated, each in 3 languages, using Scribus Generator for the EU Interreg ResilientWEB project. Whole deck used to be downloadable for free at [resilientweb.eu](http://resilientweb.eu/en/tools/resilience-toolkit/#toolkit)

#### Scribus material:

[Template](https://github.com/berteh/ScribusGenerator/files/5822830/ResilientWebCards_draft.sla.txt) and 
[sample data set](https://github.com/berteh/ScribusGenerator/files/5822855/141023_resweb-cards-prototype-partial.csv.txt) (remove txt extension)

The template uses dynamic texts in different layers (1 per language), dynamic colors to change the background and decorations outline and fill colors, and many dynamic pictures for illustrations, icons, qrcodes and more:

[<img src="https://user-images.githubusercontent.com/36950/104776607-9efdec80-577a-11eb-999d-5145cd5cb043.jpg" alt="ResilientWEB Deck template" width="350px">](https://user-images.githubusercontent.com/36950/104776607-9efdec80-577a-11eb-999d-5145cd5cb043.jpg)

The result if a full double sided cards deck in multiple languages [sample FR SLA card](https://github.com/berteh/ScribusGenerator/files/5822833/watch.sla.txt)

[<img src="https://user-images.githubusercontent.com/36950/104776953-306d5e80-577b-11eb-835d-a9c8493c66f7.jpg" alt="function EN card" width="350px">](https://user-images.githubusercontent.com/36950/104776953-306d5e80-577b-11eb-835d-a9c8493c66f7.jpg)
[<img src="https://user-images.githubusercontent.com/36950/104777132-76c2bd80-577b-11eb-9811-812d96374911.jpg" alt="watch FR card" width="350px">](https://user-images.githubusercontent.com/36950/104777132-76c2bd80-577b-11eb-9811-812d96374911.jpg)

#### Some context and explanations:

[<img src="https://image.slidesharecdn.com/resiliencedesigntoolkitextract-160115143849/95/resilience-design-toolkit-50-ingredients-for-sustainable-business-model-innovation-19-638.jpg?cb=1452877802" alt="Deck of 30 cards for sustainable business innovation" width="350px">](https://image.slidesharecdn.com/resiliencedesigntoolkitextract-160115143849/95/resilience-design-toolkit-50-ingredients-for-sustainable-business-model-innovation-19-638.jpg?cb=1452877802)

### Deck Cards Game
A Monsters Game Cards based on [Dungeon World](http://www.dungeon-world.com/) is available in the [MonsterCards](https://github.com/berteh/ScribusGenerator/tree/master/example/MonsterCards) directory (template and data), created by [Dustin Andrews](https://github.com/dustinandrews):

[<img src="https://github.com/berteh/ScribusGenerator/raw/master/pic/MonsterCards_partial.png" alt="Example card deck of monsters, by Dustin Andrew" width="300px">](https://github.com/berteh/ScribusGenerator/raw/master/example/MonsterCards/MonsterCards_partial.pdf)

### Other games cards
[drentsoft](https://github.com/drentsoft) has created beautiful graphic custom cards using ScribusGenerator and (many) SVG graphics bits:

![image](https://user-images.githubusercontent.com/1520613/201503868-60c75f28-bc03-4ff6-9293-77bbbd51e5f5.png)

### Business Cards
The business cards example from the [howto video](https://www.youtube.com/embed/kMsRn38TOiQ), its [template](https://github.com/berteh/ScribusGenerator/blob/master/example/Business_Card.sla) and [data](https://github.com/berteh/ScribusGenerator/blob/master/example/Business_Card.csv).

[<img src="https://github.com/berteh/ScribusGenerator/raw/master/pic/mergedSLA.png" alt="Single SLA file with all business cards of the company... in a few minutes!" width="200px">](https://github.com/berteh/ScribusGenerator/blob/master/example/)


## command-line ideas

How do you use ScribusGenerator in combination with other tools via the command-line?



## How to use multiple records on a single page ? (%SG_NEXT-RECORD%)
(this section used to be a <a id="Cards deck walkthrough">Cards deck walkthrough</a>)

The feature to include several data records on a single page (or document) works great but is error prone, please read (and improve) our dedicated wiki page: https://github.com/berteh/ScribusGenerator/wiki/How-to-use-%25SG_NEXT-RECORD%25


## Tips and tricks
### Lists in CSV
Create nice lists from CSV by using any UTF-8 character that would display as a nice bullet directly in your CSV. This character needs to be supported by the font in this particular scribus text paragraph. Some examples:

    Simple list," • Green
    • Red
    • Blue"
    Funny list," ● Green
    ↝ Red
    ∘ Blue
    😁 Purple
    ☆ Yellow, and
    ✔ Pink"

Just copy-past the utf-8 symbol from any characters table on the internet, like https://unicode-table.com/en/#emoticons... and make sure you save your CSV as UTF-8.

### linefeed / carriage return (and tabulation) in CSV data
As seen in the examples above, you can use the `return` (linefeed) character in your data. Just make sure this _text is quoted_ is the CSV.

Linefeed in googlesheets is `ctrl+return`.

Same goes for a `tabulation` character.


### Advanced dynamic attributes

To update dynamically the attribute of your choice (rotation, drop shadow shade, line type,... you name it), just create 1 scribus document with one variant, save it, make the single (attribute) change, saved under another name and do a "diff" comparison between the 2 files. The only difference between the 2 files is then exactly the attribute you need to update dynamically with Scribus Generator.




# WARNING for advanced users
The former ways of using [SGAttributes](http://berteh.github.io/ScribusGenerator/#more-advanced-uses) is no longer available in Scribus 1.5.3 since the GUI was "improved" by restricting the "Type" of Attributes. I thus had to slightly change the syntax of the Attributes, as explained in [the documentation](http://berteh.github.io/ScribusGenerator/#changes-in-sgattribute-syntax)  ... Please update your template accordingly ([a script](https://github.com/berteh/ScribusGenerator/blob/master/ConvertSGAttributesToSG27.py) is also provided to do it automatically if you have many SGAttributes)