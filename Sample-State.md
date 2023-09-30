```{
  entities: {
    recipes: {
      1: {
        id: 1,
        name: "Pad Thai",
        cuisineId: 1, 
        authorId: 4, 
        servings: 2,
        timeRequired: "25 minutes",
        ingredientList: [1, 2, 3],
        directions: [
          "Cook rice noodles according to package instructions. Drain and set aside.",`
          "In a wok or large skillet, heat vegetable oil over medium heat. Add sliced chicken and cook until no longer pink.",
          "Push the chicken to one side and pour beaten eggs into the empty space. Scramble the eggs and mix with the chicken.",
          "Add sliced bell pepper, julienned carrot, and cooked rice noodles to the wok. Stir in soy sauce, fish sauce, tamarind paste, and brown sugar.",
          "Toss everything together until well combined and heated through.",
          "Serve hot."
        ]
      },
      2: {
        id: 2,
        name: "Yakisoba",
        cuisineId: 2,
        authorId: 5, 
        servings: 4,
        timeRequired: "25 minutes",
        ingredientList: [4, 5, 6],
        directions: [
          "Cook yakisoba noodles according to package instructions. Drain and set aside.",
          "In a wok or large skillet, heat vegetable oil over medium heat. Add sliced pork and stir-fry until cooked through.",
          "Add julienned carrot, shredded cabbage, and sliced onion. Stir-fry until vegetables are tender.",
          "Add yakisoba noodles to the wok, then drizzle with oyster sauce, soy sauce, and Worcestershire sauce. Toss until well combined.",
          "Sprinkle sesame seeds over the noodles and toss once more.",
          "Serve hot, garnished with chopped green onions."
        ]
      },
      3: {
        id: 3,
        name: "Chicken Noodle Soup",
        cuisineId: 3,
        authorId: 7, 
        servings: 4,
        timeRequired: "45 minutes",
        ingredientList: [7, 8, 9],
        directions: [
          "In a large pot, sauté chopped onion and minced garlic until translucent.",
          "Add chicken broth, sliced carrots, sliced celery, thyme, bay leaf, salt, and pepper. Bring to a boil.",
          "Add the noodles and cook according to the package instructions.",
          "Stir in the shredded chicken and continue to cook until the noodles are done.",
          "Discard the bay leaf and season with additional salt and pepper if needed.",
          "Serve hot, garnished with parsley and green onions."
        ]
      },
     },
    },
    ingredients: {
      1: {
        id: 1,
        recipeId: 1,
        name: "rice_noodles",
        serving: 200g
      },
      3: {
        id: 3,
        recipeId: 1,
        name: "eggs",
        serving: 2
      }
    },
    cuisines: {
      1: {
        id: 1,
        name: "Thai"
      },
      2: {
        id: 2,
        name: "Japanese"
      }
    },
    users: {
      11: {
        id: 11,
        username: "gordon_ramsay",
        icon: "fa-solid fa-pizza-slice"       
      },
      25: {
        id: 25,
        username: "bobby_flay",
        icon: "fa-solid fa-fish-fins"
      }
    },
    ratings: {
      8: {
        id: 8,
        userId: 2,
        recipeId: 3,
        rating: 4,
        comment: "Too many ingredients and steps",       
      },
      9: {
        id: 9,
        userId: 4,
        recipeId: 6,
        rating: 5,
        comment: "Delicious!",        
      },
    },
    savedRecipes: {
      14: {
        id: 8,
        userId: 5,
        recipeId: 2,
        notes: "I'd use less garlic next time"    
      },
      15: {
        id: 9,
        userId: 5,
        recipeId: 3,
        notes: "Needed some spice!"       
      },
    },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    rating: ["Please rate the recipe to submit your feedback"],
  },
  session: { currentUserId: 25 }
}