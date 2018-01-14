<h2>Class methode as event handler</h2>
<b>wb_set_handler(window, array($this, '<methode name>');</b><br>
<pre>class Window{
    private $mainwin = null;
    public function __construct(){
        //TODO create a window<br>
        $this->mainwin = wb_create_window(...)
        wb_set_handler($this->mainwin, array($this, "eventHandler");
    }
    public function eventHandler($window, $id, $ctrl=0, $lparam=0, $lparam2=0, $lparam3=0)}
        //TODO write your handler code<br>
    }
}</pre>
<br>
<h2>Class methode as listview color handler</h2>
<pre>class Window{
    private $mainwin = null;
    private $ctrl_list = null;

    public function __construct(){
        //TODO create a window<br>
        $this->mainwin = wb_create_window(...)
        $this->ctrl_list = wb_create_control(...)
        wb_set_handler($this->mainwin, array($this, "eventHandler");
        wb_set_handler($this->ctrl_list, array($this, "colorHandler");
    }

    public function eventHandler($window, $id, $ctrl=0, $lparam=0, $lparam2=0, $lparam3=0)}
        //TODO write your handler code<br>
    }

    function colorHandler($window, $id, $ctrl=0, $lparam=0, $lparam2=0, $lparam3=0)
    {
        $fore = NOCOLOR;
        $back = NOCOLOR;

        switch($lparam2) //Column
        {
            case -1 : return WBC_LV_COLUMNS; //Switch to column mode
            //case -1 : break;    //Line mode set line color
            case 0 : return WBC_LV_DEFAULT;  //Do not change column 0        $fore = 0x00ff00; break;
            case 1 : $fore = 0; break;
            case 2 : $fore = CYAN; break;
            case 3 : $fore = GREEN; break;
            case 4 : $fore = wb_RGB(255,0,255); break;
        }
        if ($lparam > 0) //Line
        {
            $back =  BLUE; //wb_RGB(255,0,0);
        }
        return wb_set_listview_color($lparam3, $fore, $back);
    }
}
</pre>
