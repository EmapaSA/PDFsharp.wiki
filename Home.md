Fork biblioteki PDFSharp zmodyfikowany tak by można było tworzyć warstwy w PDFach ( Optional Content Groups).

Przykładowe użycie można znaleźć w „obumarłym” module EmapiServera nazwanym SpatialSource. W klasie PdfPainter w metodzie add_layer na początku wywołujemy metodę BeginMarkedContentPropList.

Wszystko co zostanie dodane do PDFa aż do wywołania metody EndMarkedContent będzie należało do jednej warstwy.
Można później znów wywołać metodę BeginMarkedContentPropList z tą wartością parametru layerName i znów wszystkie dodawane elementy dokumentu będą należeć do jednej warstwy.

Trzecia metoda AddOCG dodaje definicję warstwy do dokumentu tak by w otwartym PDFie była ona widoczna na liście warstw możliwych do włączania/wyłączania.

```C#
var mapGraphics = PdfSharp.Drawing.XGraphics.FromPdfPage(page, XGraphicsUnit.Millimeter);
mapGraphics.BeginMarkedContentPropList(layer.Item1);
//blah, blah, blah, working hard adding stuff...
mapGraphics.EndMarkedContent();

//need to add a layer to the resources too...
var rsx = (page.Elements["/Resources"] as PdfSharp.Pdf.Advanced.PdfResources);
rsx.AddOCG("LayerName", "LayerCaption", isOff=false);
```
