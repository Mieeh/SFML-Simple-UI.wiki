# Creating, displaying and using buttons in your application

## Constructor for creating basic button   
`Button(sf::Vector2f p_size, sf::Color p_color);`   
This creates a object with a **p_size rectangle** and with **p_color as fill color**.

### Example for setting up text inside a button object
`button->setFont(font);`   
`button->setCharSize(20);`   
`button->setString("Play");`   
`button->centerTextWithinRect();`   

### Example for creating, displaying and using a button                  

- Declare new pointer   
`ui::Button *button`   
`button = new Button(sf::Vector2f(75,35), sf::Color::Blue)`   

- Displaying the button   
`button-draw(window)`   