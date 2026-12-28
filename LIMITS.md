# Limits

A template comes from your program, and its values may come from anyone. The limits on values, output and steps protect the
program from strangers. The limits on templates find mistakes. **This library is not made for templates from strangers.** This
page gives the reason for each number that stands in the code.

A list in a list, and that in another, can make a huge page of a small set of values. So `Defaults` lets a page have 16 MiB and
run 2,000,000 steps, which is far more than a page that people read. The slowest template that we found takes 1.5 seconds for them
on a Mac with an M1, and 2.4 seconds if it is built without `-O`. `RenderWithin` and `Open` take your own numbers. Beyond
them `Render` and `Next` give `OutputLimit` or `StepLimit`, and the bytes that a stream has given are an unfinished page.

To find a value, its name is compared with those of the set in turn. When only tags counted as steps, a page with three loops inside
each other and 127 names in a set took up to 14 seconds for 2,000,000 of them, and long names that begin alike took 98. So every 8
names looked through count as one step more, and 4 characters compared count as one name. A page with few names pays about one step
more for a tag.

## longest-template
- Value: 1048576
- Why: a page that a person writes has some thousand characters. A megabyte is a wrong file, or data that belongs in the values.
- At the limit: `Compile` gives `TooLarge`.

## open-blocks
- Value: 32
- Why: the open blocks stand in an array, so rendering calls nothing again for a level and needs no more stack. No page that a
  person can read has 32 blocks inside each other.
- At the limit: `Compile` gives `TooDeep` at the block.

## names-in-a-set
- Value: 128
- Why: the names stand in an array inside `Values`, so that a set can be assigned like a number. A page with more fields has them
  in lists or in the sets of its rows, which have 128 names each.
- At the limit: `Check` and `Render` give `TooManyNames`.

## length-of-a-name
- Value: 64
- Why: these are names that a person writes in a template.
- At the limit: a longer one gives `InvalidName` in a set of values, and `Syntax` in a template.

## data-in-a-set
- Value: 16777216
- Why: a set of values holds a copy of its data. It is as much as a page may have by default. What is larger does not belong in a
  page.
- At the limit: `Check` and `Render` give `TooLarge`.

## longest-html-name
- Value: 128
- Why: the longest names in HTML and SVG have fewer than 30 characters, and names that a person makes with `data-` or for a custom
  element stay far below 128.
- At the limit: `Compile` gives `Markup` at the name.

## names-in-a-tag
- Value: 8192
- Why: a browser drops the second attribute of a name, so `Compile` compares each name with those before it. That takes more than
  twice the time for twice the names. A tag with as many short names as fit, 1639 of them, takes about 0.1 to 0.2 seconds with
  `-O` and 0.2 to 0.3 without, on an Apple computer with other work running. The same number bounds the names of the open elements
  inside `svg` and `math`.
- At the limit: `Compile` gives `Markup` for a tag, and `TooDeep` for open elements.

## longest-reference
- Value: 40
- Why: only the first characters decide whether a reference such as `&#63;` stands for `?`, `#`, a slash or a tab. The longest name in HTML has
  31.
- At the limit: nothing happens. The rest is not looked at.

## longest-scheme
- Value: 8
- Why: the schemes that a value may have are `http`, `https` and `mailto`, and `tel` where the template itself writes it. Seven
  characters and an end mark are enough to know them.
- At the limit: a longer scheme is none of these. In the template, `Compile` or `Render` gives `UnsafeURL`. If a value has it, the
  colon becomes `%3A` and the status is `Ok`.

## quoted-tag
- Value: 80
- Why: `Explain` repeats the tag that is wrong, and it should stay one line.
- At the limit: the tag is cut and `...` follows.

## blocks-for-copying
- Value: 256, 1024, 4096
- Why: bytes are gathered in an array and added to a value a block at a time, because adding them one by one copies the whole
  value each time. For the same reason only the last names of the open elements in `svg` and `math` are copied when an element
  ends: at most 256 characters and one more name.
- At the limit: nothing happens. The block is handed over and the next one begins.

## layout-of-the-data
- Value: 4
- Why: a list keeps the sizes of its parts in four bytes, which hold far more than a set of values can have.
- At the limit: nothing happens.

## fixed-by-the-standard
- Value: 2, 3, 4, 128, 224, 240
- Why: UTF-8 and HTML fix them: the bytes of one character, and the length of `#x3f`.
- At the limit: nothing happens.
