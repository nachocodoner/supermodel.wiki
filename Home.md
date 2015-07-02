Hi everyone!

Supermodel is an amazing Backbone plugin for model tracking. It creates a lightweight solution. However, there are some features I miss by this kind of library. Because of that, I will get my ideas across and implement them little by little.

# Local relationships
Supermodel provides a way to make relationships between models. Yet, it is not able to set them up unless you have a remote identification (idAtributte). It steps away from the idea of building offline web applications. For this reason, I will enable supermodel the possibility to make relationships between local models (identified by cid) and when a remote identification is available, it will change references automatically. It will work for all kind of relationships supported by supermodel (one-to-one, many-to-one, many-to-many).

# Includes JSON
When "toJSON" method from models is executed, we sometimes need that relationships defined with the model are also parsed to JSON, such as it is likely needed for templating and persistence tasks. Supermodel will be updated to define the JSON parse options in both relationship and persistence call level.

