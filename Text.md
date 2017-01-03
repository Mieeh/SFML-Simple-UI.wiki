# Creating and displaying text elements

## Creating empty text with font loaded
The constructor for creating an **empty text label** with a font loaded looks like this:          
`TextLabel(const sf::Font& p_font);`  
This creates a object with a font loaded, can be used when knowing that a text will be displayed at a **later point** in the program.   
   
When you're creating text for displaying for example **score** or **title text** this constructor should be used instead:   
`TextLabel(const sf::Font& p_font, const std::string& p_text, unsigned int p_fontSize);`   
   
### Example for creating and displaying text

- Declare a new pointer      
`ui::TextLabel *text`      
`text = new ui::TextLabel(font, "Hello World", 34)`      

- Draw text to a window   
`text->draw(window)`   

![](http://imgur.com/M1cyWoy)

List for all TextLabel.h functions:

* draw(sf::RenderTarget &target) 
* std::string &getText()
* setText(std::string a_text)
* setColor(sf::Color a_color)
* setFontSize(unsigned int a_size)
* setPosition(sf::Vector2f a_pos)
* setFont(sf::Font const &a_font)
* centerText(sf::RenderWindow &a_window)