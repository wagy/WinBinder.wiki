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
            case 0 : return WBC_LV_DEFAULT;  //Do not change column 0 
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
<br>
<h2>New function in wb_windows.inc.php</h2>
<pre>
/**
 * Set color RGB style
 *
 * @param $r
 * @param $g
 * @param $b
 * @return int   0xBBGGRR
 */
function wb_RGB($r, $g, $b)
{
    return ($b << 16) + ($g << 8) + $r;
}
</pre>
<pre>
/**
 * Set listeview colors
 *
 * @param int $lparam3 Address (send by listview color handler)
 *                     of color struct  {mode:0, foreground:0, background:0} C style
 * @param int $fore    0xBBGGRR [optional]
 * @param int $back    0xBBGGRR [optional]
 * @return int WBC_LV_DEFAULT|WBC_LV_DRAW     Set new color
 */
function wb_set_listview_color($lparam3=0, $fore=NOCOLOR, $back=NOCOLOR)
{
    $ret = WBC_LV_DEFAULT;
    if ($lparam3 > 0)
    {
        $mode = WBC_LV_NONE;
        $setfore = 0;
        $setback = 0;
        if ($fore != NOCOLOR)
        {
            $mode |= WBC_LV_FORE;
            $setfore = $fore;
        }
        if ($back != NOCOLOR)
        {
            $mode |= WBC_LV_BACK;
            $setback = $back;
        }
        if ($mode != WBC_LV_NONE)
	{
            wb_poke($lparam3, pack("iLL", $mode, $setfore, $setback), 12);
            $ret = WBC_LV_DRAW;
	}
    }
    return $ret;
}

</pre>

