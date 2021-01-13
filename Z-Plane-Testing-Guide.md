`page size` = the number of z-planes that can be shown in the carousel.

1. The z plane carousel should only be visible for images having multiple (or greater than a certain threshold) z-planes.
2. When the previous button is disabled in the carousel, clicking on it should not do anything, similarly for the next button.
3. Clicking on previous & next button should change the list of z planes currently visible in the carousel, i.e.
	- The previous set of z planes should be fetched when the previous button is clicked. Eg: Current z plane = 11-15, page size = 5, clicking previous should show z plane 6-10.
	- The next set of z planes should be fetched when the next button is clicked. Eg: Current z planes = 11-15, page size = 5, clicking previous should show z plane 16-20.
	- While the new list of z planes is being fetched, a loader should be shown over the carousel, and click events should not be registered on the carousel during this fetch time.
4. Clicking on any z-plane in the carousel should, select that z-plane (i.e. make it active).
	- The main image shown in the OSD should also change to show the correct z-plane of the image.
	- Current `z index` shown above the carousel should also be updated.
5. When the size of the page is shrinked, the content shown in the carousel should also change. For eg.
	- current z plane = 1-10, current page size = 10; 
	- new page size = 5 (page size decreased), => z planes shown = 1-5
6. When the size of the page is increased, more z planes will be fetched to be shown in the carousel. For eg. 
	- current z plane = 1-10, current page size = 10; 
	- new page size = 15 (page size increased), new fetched z planes = 11-15, => z planes shown = 1-15
7. When the number of z planes retrieved from the server are less than the page size, all the z planes, in this case, should be left aligned in the carousel. In all other cases (i.e. the number of z planes retrieved from the server are equal to the page size) they should be center aligned.