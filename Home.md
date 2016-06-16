Changes for draggable

var obj = jQuery("#combinerContainer");
        var map_width = obj.width();
        var map_height = obj.height();
        var map_top = obj.offset().top;
        var map_bottom = map_top + map_height;
        var map_left = obj.offset().left;
        var map_right = map_left + map_width;
        var imagePos = $(this).position();
        if((imagePos.left + 250) >= map_left && (imagePos.left + 250) <= map_right && (imagePos.top + 160) >= map_top  && (imagePos.top + 160) <= map_bottom ){
            var dropSpot = imagePos.appendTo("#combiner").attr("id", "Parent1").draggable({cancel: "#Parent1"});
        }

        