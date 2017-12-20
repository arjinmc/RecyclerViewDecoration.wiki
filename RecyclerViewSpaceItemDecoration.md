It's a child class extends RecyclerViewItemDecoration. It just only use for spacing without any drawable. 

Also use Builder to create, like:
```java
RecyclerViewSpaceItemDecoration.Builder(context).create()
```

## Attribute

###  margin(int margin)
to <strong>LinearLayout</strong>: control the horizontal or vertical spacing.  
to <strong>GridLayout</strong>: control both horizontal and vertiacl spacing.  

### marginHorizontal(int margin) and marginVertical(int margin)
Only use for <strong>GridLayout</strong> to control horizontal and vertical spacing.