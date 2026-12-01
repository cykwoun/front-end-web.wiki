# FIELD NOTES

For this experiment, I created 1000dex, a fictional shop selling custom-designed DJ decks. The visual direction was inspired by the raw, product-focused layout of Online Ceramics. I used a black background and minimal text so the colorful deck images remain the main focus.

I created a reusable custom HTML element called <deck-product>. The same component generates all three product cards, while product data determines each deck’s image, name, price, accent color, and sound. This allowed me to create repetition without making every product feel identical.

The JavaScript is separated into modules:

products.js stores product information.

deck-product.js defines the reusable product component.

sound-engine.js generates each product’s sound preview.

store.js manages the shared cart state.

cart-drawer.js controls the reusable cart interface.

main.js connects the different systems.

The Preview button plays a short synthesized pattern unique to each deck. The Add button places the selected product in a shared cart. Because the products use the same store system, changes to the cart count and drawer are reflected across the entire page.

I also tested the experience with keyboard navigation. Users can move between product cards with the arrow keys, press P or Enter to hear a preview, press A to add a product, press C to open the cart, and use Escape to close it.

The main design challenge was deciding how much information to display. The first version included a large landing section and descriptive text, but it distracted from the products. Removing those sections made the experience more direct and strengthened the repeated product-card system.

[EXPERIMENT](https://cykwoun.github.io/front_end_web_exercise/week-12%20ex/)

# DESIGN PRESENTATION

[PRESENTATION](https://www.figma.com/proto/R8JGsVE3nKQRY7ZmpDtFWG/Untitled?node-id=1-101&viewport=481%2C147%2C0.06&t=6q8hg054FZUisQxm-1&scaling=scale-down-width&content-scaling=fixed&page-id=0%3A1)
