# Creating and displaying text elements

## Creating empty text with font loaded
The constructor for creating an **empty text label** with a font loaded looks like this:          
`TextLabel(const sf::Font& p_font);`  
This creates a object with a font loaded, can be used when knowing that a text will be displayed at a **later point** in the program.   
   
When you're creating text for displaying for example **score** or **title text** this constructor should be used instead:   
`TextLabel(const sf::Font& p_font, const std::string& p_text, unsigned int p_fontSize);`   
   
### Example for creating text and displaying it

 -1. Declare a new pointer   -2. KMS
`ui::TextLabel *text`   
`text = new ui::TextLabel(font, "Hello World", 24)`   


