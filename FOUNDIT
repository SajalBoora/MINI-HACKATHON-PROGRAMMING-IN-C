#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define MAX_ITEMS 500
#define DATA_FILE "items.dat"

typedef struct {
    int id;
    char type[20];
    char name[100];
    char category[60];
    char location[100];
    char description[300];
} Item;

static Item items[MAX_ITEMS];
static int count = 0;

static void readLine(const char *prompt, char *dest, size_t size) {
    int ch;
    for (;;) {
        printf("%s", prompt);
        if (!fgets(dest, (int)size, stdin)) {
            puts("\nInput ended. Exiting.");
            exit(0);
        }
        size_t len = strlen(dest);
        if (len && dest[len - 1] == '\n') dest[--len] = '\0';
        else while ((ch = getchar()) != '\n' && ch != EOF) {}
        if (len && dest[len - 1] == '\r') dest[--len] = '\0';
        if (strspn(dest, " \t") != len) return;
        puts("This field cannot be empty. Try again.");
    }
}

static int menuChoice(int low, int high) {
    char buf[40], extra;
    int choice;
    for (;;) {
        readLine("Enter your choice: ", buf, sizeof(buf));
        if (sscanf(buf, "%d %c", &choice, &extra) == 1 &&
            choice >= low && choice <= high) return choice;
        printf("Please enter a number from %d to %d.\n", low, high);
    }
}

static int containsIgnoreCase(const char *text, const char *search) {
    if (!*search) return 1;
    for (; *text; ++text) {
        const char *a = text, *b = search;
        while (*a && *b && tolower((unsigned char)*a) == tolower((unsigned char)*b)) {
            ++a; ++b;
        }
        if (!*b) return 1;
    }
    return 0;
}

static void loadItems(void) {
    FILE *fp = fopen(DATA_FILE, "rb");
    if (!fp) return;
    count = 0;
    while (count < MAX_ITEMS && fread(&items[count], sizeof(Item), 1, fp) == 1) {
        items[count].type[sizeof(items[count].type)-1] = '\0';
        items[count].name[sizeof(items[count].name)-1] = '\0';
        items[count].category[sizeof(items[count].category)-1] = '\0';
        items[count].location[sizeof(items[count].location)-1] = '\0';
        items[count].description[sizeof(items[count].description)-1] = '\0';
        ++count;
    }
    fclose(fp);
}

static int saveItem(const Item *item) {
    FILE *fp = fopen(DATA_FILE, "ab");
    if (!fp) return 0;
    int ok = fwrite(item, sizeof(Item), 1, fp) == 1;
    if (fclose(fp) != 0) ok = 0;
    return ok;
}

static void showItem(const Item *it) {
    puts("----------------------------------------");
    printf("Report ID   : #%d\n", it->id);
    printf("Report Type : %s\n", it->type);
    printf("Item Name   : %s\n", it->name);
    printf("Category    : %s\n", it->category);
    printf("Location    : %s\n", it->location);
    printf("Description : %s\n", it->description);
}

static void reportItem(const char *type) {
    if (count >= MAX_ITEMS) {
        puts("Storage is full. Cannot add more reports.");
        return;
    }
    Item item = {0};
    int maxId = 0;
    for (int i = 0; i < count; ++i)
        if (items[i].id > maxId) maxId = items[i].id;
    item.id = maxId + 1;
    snprintf(item.type, sizeof(item.type), "%s", type);
    printf("\n========== REPORT %s ITEM ==========\n", type);
    readLine("Item name: ", item.name, sizeof(item.name));
    puts("Categories: 1. Electronics  2. Books  3. Accessories  4. ID Cards  5. Other");
    int cat = menuChoice(1, 5);
    const char *categories[] = {"Electronics", "Books", "Accessories", "ID Cards", "Other"};
    snprintf(item.category, sizeof(item.category), "%s", categories[cat - 1]);
    readLine("Location: ", item.location, sizeof(item.location));
    readLine("Description: ", item.description, sizeof(item.description));
    if (saveItem(&item)) {
        items[count++] = item;
        printf("\nReport submitted successfully! Your report ID is #%d.\n", item.id);
    } else {
        puts("Storage error: report could not be saved.");
    }
}

static void viewItems(void) {
    puts("\n========== ALL LOST & FOUND ITEMS ==========");
    if (!count) { puts("No reports have been submitted yet."); return; }
    for (int i = count - 1; i >= 0; --i) showItem(&items[i]);
    puts("----------------------------------------");
    printf("Total reports: %d\n", count);
}

static void searchItems(void) {
    char search[100];
    int found = 0;
    puts("\n========== SEARCH ITEMS ==========");
    readLine("Enter item name, category, or location: ", search, sizeof(search));
    for (int i = count - 1; i >= 0; --i) {
        if (containsIgnoreCase(items[i].name, search) ||
            containsIgnoreCase(items[i].category, search) ||
            containsIgnoreCase(items[i].location, search)) {
            showItem(&items[i]);
            ++found;
        }
    }
    if (!found) puts("No matching items found.");
    else printf("\nMatching reports: %d\n", found);
}

int main(void) {
    loadItems();
    for (;;) {
        puts("\n========================================");
        puts("        FOUNDIT - LOST & FOUND");
        puts("          CAMPUS MANAGEMENT");
        puts("========================================");
        puts("1. Report Lost Item");
        puts("2. Report Found Item");
        puts("3. View All Items");
        puts("4. Search Items");
        puts("5. Exit");
        puts("========================================");
        switch (menuChoice(1, 5)) {
            case 1: reportItem("Lost"); break;
            case 2: reportItem("Found"); break;
            case 3: viewItems(); break;
            case 4: searchItems(); break;
            case 5: puts("Thank you for using FoundIt!"); return 0;
        }
    }
}
