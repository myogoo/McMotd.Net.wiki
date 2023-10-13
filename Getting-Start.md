# Welcome to the McMotd.Net wiki!

How to Make Custom Parser Using McMotd.Net

### setup
```csharp
    using McMotdParser;

    public CustomType CustommotdParser(string RawMotd){
        MotdContent motd = new McMotdParser().deserialize(RawMotd);
       /*
          return CustomType...
       */
    }
```
