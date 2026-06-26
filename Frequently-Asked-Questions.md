This page will be updated periodically to address questions that users of the shipping module have posted.

## How are package dimensions calculated?

Starting with v1.4.0 of the shipping module, each package's dimensions is calculated as the maximum width, length and height of all products in the order. For these dimensions to be included in a UPS rating request,

1. Dimensional shipping must be enabled via configuration.
2. The site's `products` table must include three fields: `products_width`, `products_length` and `products_height`.
3. At least one product in the order must have non-zero values in each of the above fields.

If all of the above conditions is met, _each_ package's dimensions are sent as the maximum width, length and height of the matching products.