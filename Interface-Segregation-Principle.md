* Hiçbir class kullanmadıgı yöntemlere bağlı olmamalıdır

### Bad Design
public interface IMultiFunction {<br/>
  public void print();<br/>
  public void scan();<br/>
  public void fax();<br/>
}<br/>

//print scan ve fax işlemini yapabilen cihaz
public class XeroxWorkCentre implements IMultiFunction{
  public void print(){
    //code
  }
  public void scan(){
    //code
  }
  public void fax(){
    //code
  }
}

//printer ve scan işlemi yapabilen cihaz
public class HpPrinter implements IMultiFunction{
  public void print(){
    //code
  }
  public void scan(){
    //code
  }
  public void fax(){
    //Exeption
  }
}

//Sadece print işlemi yapan cihaz
public class Canon implements IMultiFunction{
  public void print(){
    //code
  }
  public void scan(){
    //Exeption
  }
  public void fax(){
    //Exeption
  }
}