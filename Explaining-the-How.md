This page is to explain how each part of source code works

The PMM: This is built in a Bitmap style (just the basics of 1 being filled and 0 being empty). This is also responsible for making pages (4KB). Here is an example taken from Version 0.07:

`void* pmm_alloc_page() { for (uint32_t i = 0; i < (BITMAP_SIZE / 32); i++) {if (pmm_bitmap[i] != 0xFFFFFFFF) {for (int j = 0; j < 32; j++) {if (!(pmm_bitmap[i] & (1 << j))) {uint32_t addr = (i * 32 + j) * PAGE_SIZE; pmm_lock_page(addr); return (void*)addr;`

Each time a command (like alloc) has been executed. This looks for a page to allocate to a RAM address.






This page isn't finished