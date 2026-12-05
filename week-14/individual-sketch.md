# Individual Sketch — Week 14
**Student:** Dini Hassan    
**Date:** 12/4/26

---

## 1. Tonight's Prompt

**Step 1: Run the case.** Here is everything that happens to the shop over three days. Nothing else happens to it.

- **Tuesday.** A shop is built with espresso (100) and oat milk (40) in stock, and the manager adds the Oat Latte: $5.25, made with espresso and oat milk. At closing, the application calls `shop.save(folder)`.
- **Wednesday.** At opening, the application calls `Shop.load(folder)`. A barista marks oat milk out, which calls `shop.markOut("oat milk")`. At closing, the application calls `shop.save(folder)`.
- **Wednesday night.** A programmer renames the field `priceInCents` in `MenuItem` to `basePriceInCents`, using IntelliJ's Rename, which fixes every line that uses it. Nothing else changes. Everything compiles, and the case's test still passes.
- **Thursday.** At opening, the application calls `Shop.load(folder)`.

Answer (a), (b) and (c), each under its letter, in exactly these shapes. Replace `yes or no` with one of them and `N` with a number.

(a) On Wednesday, after oat milk is marked out:

```
Oat Latte on the counter Wednesday: yes
Oat milk objects after loading: 1
```

The `Oat Latte` object is created on Tuesday and saved at the end of the day. On Wednesday morning, when the shop is loaded, the copy that was saved is loaded into the shop.

(b) On Thursday, after loading:

```
Oat Latte's price on Thursday: $5.25
The price rule ran while loading: no
```

The name of the variable doesn't alter the functionality of the program, rather it just changes the reference to the object. As long as the methods are still used, the functionality when the save function gets called doesn't change.

(c) A class knows the shop is saved if it has any line that's there only because the shop gets saved.

```
Classes in model that know the shop is saved: 1 of 5
```

Shop.java

**Step 2: Your fix.** Change the case so that after loading, each ingredient is one object; Thursday's Oat Latte is $5.25, rename and all; and loading keeps the rule that a price must be more than zero.

Write every class you added or changed in Java, in one code block. Any approach you can make work is fine. If you're not sure your idea compiles, write it anyway and put a comment on the line you're unsure of.

```java
class SaveTest {
    @Test
    void theMenuComesBackAfterASave(@TempDir Path folder) throws Exception {
        Inventory inventory = new Inventory();
        inventory.add(new Ingredient("espresso", 100));
        inventory.add(new Ingredient("oat milk", 40));
        Shop shop = new Shop(new Menu(), inventory);
        shop.addMenuItem("Oat Latte", 525, List.of("espresso", "oat milk"));

        shop.save(folder);
        Shop loaded = Shop.load(folder);

        assertEquals(1, loaded.menuItems().size());
        assertEquals(525, loaded.menuItems().get(0).getPriceInCents());
    }
}

```

---

## 2. What I'm Not Sure About

I'm not sure how my current design will hold out following the in-class lecture. The code as presented tonight seems to be correct and accounts for the saving functionality of record keeping.

---

**Commit this file before group discussion begins.**
