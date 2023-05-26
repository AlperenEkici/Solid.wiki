* Hiçbir class kullanmadıgı yöntemlere bağlı olmamalıdır

### Bad Design
public interface IMultiFunction {<br/>
  <p/>public void print();<br/>
 <p/> public void scan();<br/>
 <p/> public void fax();<br/>
}<br/>

//print scan ve fax işlemini yapabilen cihaz <br/>
public class XeroxWorkCentre implements IMultiFunction{ <br/>
  public void print(){ <br/>
    //code <br/>
  } <br/>
  public void scan(){ <br/>
    //code <br/>
  } <br/>
  public void fax(){ <br/>
    //code <br/>
  } <br/>
} <br/>

//printer ve scan işlemi yapabilen cihaz <br/>
public class HpPrinter implements IMultiFunction{ <br/>
  public void print(){ <br/>
    //code <br/>
  } <br/>
  public void scan(){ <br/>
    //code <br/>
  } <br/>
  public void fax(){ <br/>
    //Exeption <br/>
  } <br/>
} <br/>

//Sadece print işlemi yapan cihaz <br/>
public class Canon implements IMultiFunction{ <br/>
  public void print(){ <br/>
    //code <br/> 
  } <br/>
  public void scan(){ <br/>
    //Exeption <br/>
  } <br/>
  public void fax(){ <br/>
    //Exeption <br/>
  } <br/>
} <br/>