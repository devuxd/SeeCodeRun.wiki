###Warming up: [Understanding GitHub Syntax](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
#The Storm
```js
attached(){
    let self = this;
    console.log("this", this);
//[more code]
    $editorTooltip.on('shown.bs.popover', function () {
      console.log("pop", this);
      let $popoverContentTreeViewContainer = $("#" + $(this).attr("aria-describedby"));

      $popoverContentTreeViewContainer.find(".collapsibleList li").on("click", function (event) {
        if ($(event.target).hasClass("collapsibleListOpen")) {
          let maxX = $("#previewTab").offset().left;
          let maxWidth = maxX - $popoverContentTreeViewContainer.offset().left - 6;//padding
          let $treeView = $("#treeViewContent");
          if ($treeView.width() > maxWidth) {
            $popoverContentTreeViewContainer.width(maxWidth);
            console.log("width changed");
          }
          console.log("List open, tooltip width: ", $popoverContentTreeViewContainer.width(), "max width", maxWidth, "splitter x", maxX, "tooltip left", $popoverContentTreeViewContainer.offset().left, "tree width", $treeView.width());
        }
        if ($(event.target).hasClass("collapsibleListClosed")) {
          console.log("List Closed, tooltip width: ", $popoverContentTreeViewContainer.width());
        }
      });

      $popoverContentTreeViewContainer.resizable({
        handles: "n, e, s, w"
      });
      $editorTooltip.on("hidden.bs.popover", function(){
        $popoverContentTreeViewContainer.width("inherit");
      });
    });
//[more code]
```
#Why is so perfect?

##Attached: An aurelia  lifecycle callback
```js
attached(){
...
}
```