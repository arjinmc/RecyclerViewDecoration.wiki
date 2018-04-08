It's a child class extends RecyclerView.ItemDecoration. No need to tell it,it will auto find the RecyclerView LayoutManager when it draws. Use <strong>RecyclerViewItemDecoration.Builder(Context).create()</strong> to new a ItemDecoration.

# Common Attribute

## drawable
Use a bitmap or ninepatch image as a ItemDecoration.
* drawableID(R.drawable.diver)

## color
Change the Color of the ItemDecoration. Use one of these method blow:
* color(int color)
* color(String colorStr)

## thickness
the thickness of the ItemDecoration.
* thickness(int thickness)

## dash
If you want to use dash line to make a ItemDecoration, set these <strong>both</strong> attributes
1. dashWidth(int dashWidth)
2. dashGap(int dashGap)

# Mode
It has two modes support by the LayoutManager of RecyclerView. 
1. LinearLayout
2. GridLayout

## LinearLayout

### padding
* paddingStart(int padding) -- Set paddingStart
* paddingEnd(int padding) --  Set paddingEnd

### first / last line
* firstLineVisible(boolean visible) -- Set if the top of the first item to show a ItemDecoration
* lastLineVisible(boolean visible) -- Set if the bottom of the last item to show a ItemDecoration

### ignoreType
* ignoreTypes(int[])  -- Set the viewTypes of RecyclerView which won't draw a ItemDecoration

## GridLayout

### Control the borders of Grid
* gridLeftVisible(boolean visible) -- Set if need to show left border
* gridTopVisible(boolean visible) -- Set if need to show top border
* gridRightVisible(boolean visible) -- Set if need to show right border
* gridBottomVisible(boolean visible) -- Set if need to show bottom border

### Control the spacing when not use drawableID attribute
* gridHorizontalSpacing(int padding) -- Set the horizontalSpacing
* gridVerticalSpacing(int padding) -- Set the VerticalSpacing