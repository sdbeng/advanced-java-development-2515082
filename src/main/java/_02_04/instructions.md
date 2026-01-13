# Instructions for _02_04

## Concept
- Polymorphism and using collections of an abstract type.

## Before state
- An abstract `ClothingItem` and concrete `ShirtItem`/`JacketItem` exist.
- `ClothingSite.checkoutItem(ClothingItem)` prints a single item, but no `main` or collection usage is present.

## End state
- The same class hierarchy, plus a `main` method in `ClothingSite` that:
  - Creates `ShirtItem` and `JacketItem` and calls `checkoutItem` for each.
  - Builds a `List<ClothingItem>` and calls `checkoutAllItems(List<ClothingItem>)` which iterates and reuses `checkoutItem`.

## Teacher intent / Learning objectives
- Show how an abstract base type (`ClothingItem`) enables writing methods that accept any concrete subtype.
- Demonstrate polymorphism by calling the same method on different concrete implementations.
- Teach organizing multiple objects via `List<ClothingItem>` and processing them with a loop.
- Reinforce writing a simple `main` to exercise classes end-to-end.

## Suggested student tasks
- Run `ClothingSite.main()` and observe output for individual and bulk checkout.
- Add a new `ClothingItem` subtype (e.g., `HatItem`) and verify it works with `checkoutAllItems`.
- Modify `checkoutAllItems` to compute and print a total price for the list.
