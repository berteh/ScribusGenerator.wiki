Welcome to the ScribusGenerator wiki!

Don't hesitate to contribute with your favorite examples in the gallery, templates and command-line tricks.

# WARNING for advanced users
The current ways of using [SGAttributes](http://berteh.github.io/ScribusGenerator/#more-advanced-uses) is no longer available in Scribus 1.5.3 since the GUI was "improved" by restricting the "Type" of Attributes. I thus had to slightly change the syntax of the Attributes, as explained in [the documentation](http://berteh.github.io/ScribusGenerator/#changes-in-sgattribute-syntax)  ... Please update your template accordingly ([a script](https://github.com/berteh/ScribusGenerator/blob/master/ConvertSGAttributesToSG27.py) is also provided to do it automatically if you have many SGAttributes)

## Tips and tricks
### Lists in CSV
Create nice lists from CSV by using any UTF-8 character that would display as a nice bullet directly in your CSV. This character needs to be supported by the font in this particular scribus text paragraph. Some examples:

    Simple list," • Green\n • Red\n • Blue"
    Funny list," ● Green\n ↝ Red\n ∘ Blue\n, 😁 Purple\n ☆ Yellow\n ✔ Pink"

Just copy-past the utf-8 symbol from any characters table on the internet, like https://unicode-table.com/en/#emoticons... and make sure you save your CSV as UTF-8.

## Gallery of examples (& some templates)

### Yearbook
A traditional student photo yearbook template created by [heat4212](https://github.com/heat4212).

It is available as [simple SLA template](https://github.com/berteh/ScribusGenerator/files/1885893/Yearbook_template.zip) (zip of 5,5kb), or [full example](https://github.com/berteh/ScribusGenerator/files/1887735/YearbookPortraitsTemplate.zip) with CSV data and random names and pictures (zip of 3Mb)

[<img src="https://user-images.githubusercontent.com/24929631/38470663-2d45f890-3b1b-11e8-8329-f3363e4bbd17.PNG" alt="Illustration: Sample Yearbook, by @heat4212" width="200px">](https://user-images.githubusercontent.com/24929631/38470663-2d45f890-3b1b-11e8-8329-f3363e4bbd17.PNG)

### Serious Game Cards Deck
The Resilience Design Cards illustrate 30 sustainable innovation principles to guide Small and Medium Enterprises. These 30 double sided pdf cards have been generated, each in 3 languages, using Scribus Generator. Whole deck can be downloaded for free at [resilientweb.eu](http://resilientweb.eu/en/tools/resilience-toolkit/#toolkit)

[<img src="https://image.slidesharecdn.com/resiliencedesigntoolkitextract-160115143849/95/resilience-design-toolkit-50-ingredients-for-sustainable-business-model-innovation-19-638.jpg?cb=1452877802" alt="Deck of 30 cards for sustainable business innovation" width="350px">](https://image.slidesharecdn.com/resiliencedesigntoolkitextract-160115143849/95/resilience-design-toolkit-50-ingredients-for-sustainable-business-model-innovation-19-638.jpg?cb=1452877802)

### Deck Cards Game
A Monsters Game Cards based on [Dungeon World](http://www.dungeon-world.com/) is available in the [MonsterCards](https://github.com/berteh/ScribusGenerator/tree/master/example/MonsterCards) directory (template and data), created by [Dustin Andrews](https://github.com/dustinandrews):

[<img src="https://github.com/berteh/ScribusGenerator/raw/master/pic/MonsterCards_partial.png" alt="Example card deck of monsters, by Dustin Andrew" width="300px">](https://github.com/berteh/ScribusGenerator/raw/master/example/MonsterCards/MonsterCards_partial.pdf)

### Business Cards
The business cards example from the [howto video](https://www.youtube.com/embed/kMsRn38TOiQ), its [template](https://github.com/berteh/ScribusGenerator/blob/master/example/Business_Card.sla) and [data](https://github.com/berteh/ScribusGenerator/blob/master/example/Business_Card.csv).

[<img src="https://github.com/berteh/ScribusGenerator/raw/master/pic/mergedSLA.png" alt="Single SLA file with all business cards of the company... in a few minutes!" width="200px">](https://github.com/berteh/ScribusGenerator/blob/master/example/)


## command-line ideas

How do you use ScribusGenerator in combination with other tools via the command-line?
