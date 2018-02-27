# System Description

The system contains two primary entities:
* Attributes
* Animals

Animals have a name, description, and optionally, an image and wikipedia link.
Attributes contain an attribute name, description, and an associated Yes/No question.

These entities have a many to many relationship in that a given Attribute may have one or more Animals exhibiting the given Attribute while a given Animal may exhibit one or more Attributes.  The system should be able to determine all of the Attributes assigned a given Animal.  Further, it should be able to determine all the Animals assigned a given Attribute.

Of course, the aim of the system is to eventually identify a single Animal.  Thus, the system uses the Yes/No questions associated to Animals to continuously narrow the list of corresponding animals until one Animal is found.  This Animal is then presented to the user.  Ideally the name, description and image is displayed.  If this is not the Animal the user is looking for, the user can then, optionally, help the system by providing additional attributes that they observe about the Animal.  They should be able to select from existing attributes that have been defined or add their own.  If the user knows the Animal, they can also provide the name and description of the Animal and, optionally, the image of the Animal.

The system will provide for another type of user, the expert user.  The expert will have the ability to assess all of the Attributes the general user has provided for an unknown Animal and, should they be able to identify the Animal, they will define the Animal associated to those Attributes.  Should the user have provided an Animal, the expert user must approve the Animal and Attributes as provided for inclusion in the system.   Of course, the expert user can, as well, define new Animals and Attributes as needed. 

# System Classes

# System Logic and Call Flows