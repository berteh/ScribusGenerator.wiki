The feature to have multiple records on a single page or in a single document does work, but is quite tricky, partially due to the Scribus SLA format and partially to implementation choices for speed.

This page gathers tips and examples. Your contribution is welcome to improve this documentation, as well as to suggest and/or implement improvements to this feature.

## Short walkthrough for multiple records from scratch

Some day a screencast might cover the topic, but in the meanwhile below is Berteh's way of doing templates with multiple records:

1.  create one item fully laidout
2.  add %SG_NEXT-RECORD% before the first element of this item, make it smaller if it's touching a text element so Scribus makes it a different (ITEXT) element entirely, that will be cleaned entirely by the script
3.  Check source code in XML editor to make sure SG_NEXT-RECORD is indeed located *before* any other variable in the source code (both in sequence AND in hierarchy, to be sure, siblings and children are OK, but no other variable should be in an ancestor of it.)
3.  Back in Scribus, group all elements of item (ctrl+g)
4.  Menu item > mutliple duplicate to duplicate as much as needed (even multiple rows)
4.  Retouch style if needed (eg ungroup to alternate colours, then regroup items separately)
5.  ungroup first element of page (ctrl+shif+g) to remove it's SG_NEXT-RECORD marker, as leaving it would skip the first record (of each page).

Run the generator script with appropriate data in "merge" mode, and enjoy the nice work result:
<a href="http://i.imgur.com/8yRVWOE.png">
  <img src="http://imgur.com/8yRVWOEl.png" />
</a>

For inspiration the relate source files, with dynamic pdf link annotations for 2 phones and mails, pictures  ([original discussions](https://github.com/berteh/ScribusGenerator/issues/157#issuecomment-647188950))

[chairs-template.B.csv.txt](https://github.com/berteh/ScribusGenerator/files/4810357/chairs-template.B.csv.txt)
[chairs-template.B.sla.txt](https://github.com/berteh/ScribusGenerator/files/4810358/chairs-template.B.sla.txt)
[chairs-template.Bdouble.sla.txt](https://github.com/berteh/ScribusGenerator/files/4810359/chairs-template.Bdouble.sla.txt)
