# Grundaufbau der IOTs
Die Funktion des IOT wird über eine JSON-Konfigdatei definiert. Diese enthält eine Auflistung von Elementen zu denen es in der "Firmware" je eine Child-Class der Class-Element gibt. Diese erstrecken sich von simplen digitalen Ein-/Ausgängen über Bus-Sensoren bis hin zu komplexen Funktionen wie Schaltuhren oder PID-Reglern.
## Konfigfile
Das Konfigurationsfile enthält neben der Auflistung aller Elemente auch allgemeine Parameter.
```json
{
  "name":Name,
  "konfig":{
    "i2c":True/False,
    "i2c_konfig":{"sda":0, "scl":1},
    "spi":True/False,
    "onewire":True/False,
    "onewire_konfig":{"pin":2},
    ...
  },
  "elements":[
    {
    "name":Name,
    "type":Type,
    ...Element spezifisch
    },{
    "name":Name,
    "type":Type,
    ...Element spezifisch
    }
  ]
}
```
## Elemente
Jedes Element setzt sich aus drei Teilen zusammen:
* Input-Vector
* Data-Vector
* Update
#### Konfig
```json
{
  "name":Name,
  "type":Type,
  "input":[],
  "data":[]
}
```
#### Code
```cpp
namespace JCA{ namespace IOT{ namespace ELEMENT{
class cRoot{
  public:
    std::vector<cInput*> Input;
    std::vector<cData*> Data;
    char Name[JCA_IOT_ELEMENT_NAME_LEN];
    char ErrorElement[JCA_IOT_ELEMENT_NAME_LEN];
    unsigned char Type;
    unsigned char QC;
    
    cRoot(const char* InName, const unsigned char InType);
    virtual void update(uint32_t DiffMillis);
    config(JsonObject& JsonObj);
    get/set
};
class cDI : public cRoot{
  public:
    cDI(...);
    virtual void update(uint32_t DiffMillis);
};
}}}
```
### Input-Vector
Der Eingangsvektor stellt die Schnittstelle zu anderen Elementen dar, es wird immer aktiv aus dem Datenvektor eines anderen Elements gelesen.
#### Konfig
```json
{
  "name":Name,
  "element":1,
  "data":5
}
```
#### Code
```cpp
namespace JCA{ namespace IOT{ namespace ELEMENT{
class cInput{
  public:
    char Name[30];
    unsigned char ElementIndex;
    unsigned char DataIndex;
    unsigned char Type;
    unsigned char QC;
    
    cInput(const char* InName, const unsigned char InType);

    void init(const unsigned char Element, const unsigned char Tag);
    bool isGood() { return (QC && 0b11000000) != 0b00000000; }
};
class cInputBool : public cInput{
  public:
    //Directaccess for internal use in Element
    bool Value;
    
    cInputBool(const char* InName);
};
}}}
```
### Data-Vector
Der Datenvektor stellt den Datenspeicher eines Elementen dar, er wird von anderen Elementen gelesen und kann von anderen Nodes gelesen und geschrieben werden.
#### Konfig
```json
{
  "name":Name,
  "value":0
}
```
#### Code
```cpp
namespace JCA{ namespace IOT{ namespace ELEMENT{
class cData{
  public:
    char Name[30];
    //Default Type for Mesh-Request:
    // 1=Bool, 2=Int, 3=Float
    unsigned char Type;
    unsigned char QC;
    
    cData(const char* InName, const unsigned char InType);
    
    bool IsGood() { return (QC && 0b11000000) != 0b00000000; }
    virtual float getFloat() { return 0.0; }
    virtual int32_t getInt() { return 0; }
    virtual bool getBool() { return false; }
    virtual void setFloat(float InValue) { ; }
    virtual void setInt(int32_t InValue) { ; }
    virtual void setBool(bool InValue) { ; }
};
class cDataBool : public cData{
  public:
    cDataBool(const char* InName, const bool initalValue);

    virtual float getFloat() { return (float)Value; }
    virtual int32_t getInt() { return (int32_t)Value; }
    virtual bool getBool() { return Value; }
    virtual void setFloat(float InValue) { value = (bool)InValue; }
    virtual void setInt(int32_t InValue) { value = (bool)InValue; }
    virtual void setBool(bool InValue) { value = InValue; }
  private:
    bool Value;
};
}}}
```
# Protokollerweiterung
Die Telegramtypen sind in vier grundlegende Bereiche aufgeteilt:
* Leitsystem: Die Antworten auf Leitsystem-Anfragen werden vom Node-Handler nicht bearbeitet.
* Intern: Datenaustausch zwischen den Nodes
* Konfiguration: Senden und Abfragen von Konfigurationsdaten
* Broadcasts: unspezifisch gesendete Daten, z.B.: Trending oder Steuerbefehle an das Netzwerk
## Wertabfrage vom Leitsystem
* Request: JCA_IOT_GetValue [Type:101, Singlecast]
* Response: JCA_IOT_Value [Type:201, Singlecast]
### JCA_IOT_GetValue
```json
[
  {
    "element":Name,
    "data":Name
  },
  ...
]
```
### JCA_IOT_Value
```json
[
  {
    "element":Name,
    "data":Name,
    "value":0
  },
  ...
]
```
## Elementabfrage vom Leisystem
Fordert ein komplettes Element mit aktuellen werten bei einem Node an.
* Request: JCA_IOT_GetElement [Type:102, Singlecast]
* Response: JCA_IOT_Element [Type:202, Singlecast]
### JCA_IOT_GetElement
```json
[
  {
    "element":Name,
  },
  ...
]
```
### JCA_IOT_Element
```json
[
  {
    "element":Name,
    "konfig":{
      "type":Type,
      ...
    }
  },
  ...
]
```
## Wert schreiben vom Leitsystem oder Node
* Request: JCA_IOT_SetValue [Type:111, Singlecast]
* Response: JCA_IOT_AckValue [Type:211, Singlecast]
### JCA_IOT_SetValue
```json
[
  {
    "element":Name,
    "data":Name,
    "value":0
  },
  ...
]
```
### JCA_IOT_AckValue
```json
[
  {
    "element":Name,
    "data":Name,
    "value":0
  },
  ...
]
```
## Wertabfrage von Nodes
Die Abfrage enthält auch das abfragende Element um die Antwort einfacher zuordnen zu können.
* Request: JCA_IOT_ReqValue [Type:121, Singlecast]
* Response: JCA_IOT_ResValue [Type:221, Singlecast]
### JCA_IOT_ReqValue
```json
[
  {
    "reqelement":Name,
    "reqdata":Name,
    "callelement":Name,
    "calldata":Name
  },
  ...
]
```
### JCA_IOT_ResValue
```json
[
  {
    "reqelement":Name,
    "reqdata":Name,
    "callelement":Name,
    "calldata":Name,
    "value":0
  },
  ...
]
```
## Konfiguration schreiben
