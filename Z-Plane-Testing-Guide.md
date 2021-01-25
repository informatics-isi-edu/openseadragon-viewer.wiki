`page size` = the number of z-planes that can be shown in the carousel.

1. The z-plane container should only be visible for images having multiple (or greater than a certain threshold) z-planes.
    - It should be visible for https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM
    - It should not be visible for https://dev.gudmap.org/chaise/viewer/#2/Gene_Expression:Image/id=18-642P?waterMark=gudmap.org&meterScaleInPixels=4554686

2. When the previous button is disabled in the z-plane container, clicking on it should not do anything, similarly when the next button is disabled, clicking on it should not do anything.
   
   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

3. Clicking on previous & next button should change the list of z planes currently visible in the z-plane container, i.e.
	- The previous set of z planes should be fetched when the previous button is clicked. Eg: Current z plane = 11-15, page size = 5, clicking previous should show z plane 6-10.
	- The next set of z planes should be fetched when the next button is clicked. Eg: Current z planes = 11-15, page size = 5, clicking previous should show z plane 16-20.
	- While the new list of z planes is being fetched, a loader should be shown over the z-plane container, and click events should not be registered on the container during this fetch time.

   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

4. Clicking on any z-plane in the z-plane container should select that z-plane (i.e. make it active).
	- The main image shown in the OSD should also change to show the correct z-plane of the image.
	- Current `z index` shown above the carousel should also be updated.

   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

5. When the size of the page is shrinked, the content shown in the z-plane container should also change. For eg.
	- current z plane = 1-10, current page size = 10; 
	- new page size = 5 (page size decreased), => z planes shown = 1-5

   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

6. When the size of the page is increased, more z planes will be fetched to be shown in the carousel. While the z planes are being fetched a loader should be shown over the container. For eg. 
	- current z plane = 1-10, current page size = 10; 
	- new page size = 15 (page size increased), new fetched z planes = 11-15, => z planes shown = 1-15

   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

7. When the number of z planes retrieved from the server are less than the page size, all the z planes, in this case, should be left aligned in the z-plane container. In all other cases (i.e. the number of z planes retrieved from the server are equal to the page size) they should be center aligned.

   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM

8. Change channel setting. Now change the z-plane by selecting a different one. The channel settings should carry forward.

   https://dev.rebuildingakidney.org/chaise/viewer/#2/Gene_Expression:Image/id=16-2GJM