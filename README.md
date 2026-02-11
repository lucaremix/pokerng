# PokéRNG

A modern, minimal Pokémon random team generator with advanced filtering options.

![PokéRNG Preview](preview.png)

## 🎮 Features

- **Advanced Filtering System**
  - Generation selection (Gen 1-9)
  - Type inclusion and exclusion
  - Evolution stage filtering (First Stage, Fully Evolved, Standalone)
  - BST (Base Stat Total) range control
  - Special categories (Legendary, Mythical, Ultra Beasts, Paradox Pokémon)

- **Modern Design**
  - Clean, minimal black theme
  - Custom background support
  - Smooth animations and transitions
  - Responsive layout for all devices
  - Professional shadows and depth effects

- **Performance**
  - Instant generation after initial load
  - Pre-loaded Pokémon database (1025 Pokémon)
  - Real-time data from PokéAPI

## 🚀 Live Demo

[View Live Demo](https://your-username.github.io/pokerng/)

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/lucaremix/pokerng.git
cd pokerng
```

2. Add your background image (optional):
   - Place `gliscor_background.png` in the root directory
   - Or modify the `background-image` URL in the CSS

3. Open `index.html` in your browser or deploy to GitHub Pages

## 🎯 How to Use

1. **Select Team Size**: Choose how many Pokémon to generate (1-6)

2. **Configure Filters**:
   - Select which generations to include
   - Choose included types (Pokémon must have at least one)
   - Choose excluded types (Pokémon with any of these will be excluded)
   - Select evolution stages
   - Set minimum and maximum BST values
   - Toggle special categories on/off

3. **Generate**: Click the "Generate Random Pokémon" button

4. **View Results**: Your random team will appear with sprites, types, generation, and BST information

## 🛠️ Technical Details

- **No dependencies**: Pure HTML, CSS, and vanilla JavaScript
- **API**: Uses [PokéAPI](https://pokeapi.co/) for real-time data
- **Font**: Inter (Google Fonts)
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)

## 📝 Customization

### Change Background
Edit line 37-42 in `index.html`:
```css
background-image: 
    linear-gradient(to bottom, rgba(0, 0, 0, 0.80), rgba(0, 0, 0, 0.80)),
    url('your-background.png');
```

### Adjust Colors
Modify CSS variables in `:root` (lines 18-30):
```css
:root {
    --bg-primary: #000000;
    --text-primary: #ffffff;
    /* ... */
}
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Created by [lucaremix](https://github.com/lucaremix)

## 🙏 Acknowledgments

- Pokémon data from [PokéAPI](https://pokeapi.co/)
- Pokémon is © 1995-2026 Nintendo / Creatures Inc. / GAME FREAK inc.

---

**Note**: This is a fan-made tool and is not affiliated with or endorsed by Nintendo, Creatures Inc., or GAME FREAK inc.
