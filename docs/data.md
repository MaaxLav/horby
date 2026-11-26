# Data

## Catalog Domain

### Product

Core attributes:

- stable ID;
- slug;
- title;
- subtitle;
- full description;
- short description;
- category reference;
- category slug;
- optional brand reference;
- current price;
- old price;
- currency;
- image gallery;
- variants;
- attributes;
- technical specifications;
- labels;
- rating;
- reviews count;
- stock status;
- SKU;
- publication flags;
- merchandising flags: featured, new, outlet;
- SEO title;
- SEO description;
- created/updated timestamps.

### Category

Core attributes:

- stable ID;
- slug;
- title;
- description;
- optional parent category;
- image;
- icon;
- display order;
- publication status;
- SEO title;
- SEO description.

### Brand

Core attributes:

- stable ID;
- slug;
- title;
- description;
- logo;
- country;
- publication status.

### Filter

Core attributes:

- stable ID;
- optional category scope;
- key;
- label;
- control type;
- options;
- minimum value;
- maximum value;
- unit;
- display order;
- publication status.

Outdoor filter concepts:

- brand;
- price;
- gender;
- size;
- color;
- season;
- weight;
- volume;
- material;
- waterproof rating;
- temperature rating;
- insulation type;
- number of persons;
- number of entrances;
- activity type.

### Banner

Core attributes:

- stable ID;
- title;
- subtitle;
- image;
- target link;
- placement;
- display order;
- publication status.

## Admin Domain

Managed entities:

- products;
- categories;
- brands;
- filters;
- banners;
- static pages;
- blog posts later;
- collections later.

Admin capabilities:

- create/edit products;
- upload product images;
- manage product variants;
- manage product attributes;
- manage category hierarchy;
- manage filters per category;
- publish/unpublish products;
- mark product as featured/new/outlet.

## Security Model

- public read access for published catalog/content data;
- admin-only writes for catalog data;
- user-owned reads/writes for profile, order, wishlist data if added.
