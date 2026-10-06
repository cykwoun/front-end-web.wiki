![alt](url)# Field notes

[repository to my work](https://github.com/cykwoun/front_end_web_exercise)

For this composition, I arranged PC Music releases as a collection that unfolds vertically. The oversized logo dominates the opening, while the navigation occupies a much smaller space above it. This establishes an order of attention: first the identity of the market, then the individual objects inside it. The empty space beneath the logo creates a pause before the products begin.

Each product repeats the same arrangement: a large image, a title, a description, and a purchase button beside the price. The repetition connects objects with very different visual styles. Giving them the same width and structure makes them feel like equal members of one collection. Their position determines when they are discovered, but each gets its own moment of attention.

One discovery about layout was that spacing can communicate belonging without a visible border. The smaller distances within each product group connect its image and information, while the larger gaps between products separate one release from the next. The white space does more than make the page feel open; it tells the viewer where one object’s story ends and another begins.

The external stylesheet uses Grid to organize the product sequence and Flexbox to keep related controls together. These choices support the relationships already present in the design. Keeping the price beside “Add to Cart,” for example, makes the two read as one decision.

With less available space, the single-column structure can keep the same reading order. The CSS reduces margins and type sizes, allows purchase controls to wrap, and stacks the footer. This raises a question I would keep exploring: how much space can I remove before the collection begins to feel crowded? The layout depends on pauses as much as it depends on the objects themselves.

# Inspired

[World Affairs](https://worldaffairs.se/#art)

This website is an official website of a record label called World Affairs, which is Yung Lean’s independent record label, and it brings together his music, art, merchandise, and tour dates.

What caught my attention was how World Affairs uses tables to organize art, music, merchandise, and tour dates. Each item becomes a row, with related information lined up across columns. This encourages you to scan and compare things rather than focus on one large image.

The layout also creates an interesting sequence: a financial ticker and a row of world clocks appear before the creative work, making the page feel like a business information board. Below that, open space separates the navigation and illustration from the dense tables.

On a narrow screen, some columns disappear. For example, the Art section hides its location column. The layout changes which information gets priority, rather than simply shrinking everything. 