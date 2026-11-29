import 'package:material_ui/material_ui.dart';

void main() {
  runApp(const BrewBloomApp());
}

class BrewBloomApp extends StatefulWidget {
  const BrewBloomApp({super.key});

  @override
  State<BrewBloomApp> createState() => _BrewBloomAppState();
}

class _BrewBloomAppState extends State<BrewBloomApp> {
  bool isDark = false;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Brew & Bloom Café',
      themeMode: isDark ? ThemeMode.dark : ThemeMode.light,
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF71866A)),
        scaffoldBackgroundColor: const Color(0xFFF7F5EF),
      ),
      darkTheme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF71866A),
          brightness: Brightness.dark,
        ),
      ),
      home: CafeMenuPage(
        isDark: isDark,
        onThemeChanged: () {
          setState(() => isDark = !isDark);
        },
      ),
    );
  }
}

class MenuItem {
  final String name;
  final String category;
  final String description;
  final double price;
  final String emoji;

  const MenuItem({
    required this.name,
    required this.category,
    required this.description,
    required this.price,
    required this.emoji,
  });
}

const List<MenuItem> menuItems = [
  MenuItem(
    name: 'Iced Matcha Latte',
    category: 'Matcha',
    description: 'Premium matcha with fresh milk and ice.',
    price: 135,
    emoji: '🍵',
  ),
  MenuItem(
    name: 'Strawberry Matcha',
    category: 'Matcha',
    description: 'Sweet strawberry milk with creamy matcha.',
    price: 150,
    emoji: '🍓',
  ),
  MenuItem(
    name: 'Spanish Latte',
    category: 'Coffee',
    description: 'Rich espresso with creamy sweet milk.',
    price: 130,
    emoji: '☕',
  ),
  MenuItem(
    name: 'Caramel Macchiato',
    category: 'Coffee',
    description: 'Espresso, milk, and caramel sweetness.',
    price: 145,
    emoji: '🥤',
  ),
  MenuItem(
    name: 'Vanilla Latte',
    category: 'Coffee',
    description: 'Smooth espresso with vanilla and milk.',
    price: 135,
    emoji: '🧋',
  ),
  MenuItem(
    name: 'Chocolate Frappe',
    category: 'Frappe',
    description: 'Chilled chocolate blended drink.',
    price: 155,
    emoji: '🍫',
  ),
  MenuItem(
    name: 'Butter Croissant',
    category: 'Pastry',
    description: 'Flaky and buttery freshly baked pastry.',
    price: 85,
    emoji: '🥐',
  ),
  MenuItem(
    name: 'Chocolate Cookie',
    category: 'Pastry',
    description: 'Soft cookie with chocolate chips.',
    price: 65,
    emoji: '🍪',
  ),
];

class CafeMenuPage extends StatefulWidget {
  final bool isDark;
  final VoidCallback onThemeChanged;

  const CafeMenuPage({
    super.key,
    required this.isDark,
    required this.onThemeChanged,
  });

  @override
  State<CafeMenuPage> createState() => _CafeMenuPageState();
}

class _CafeMenuPageState extends State<CafeMenuPage> {
  String selectedCategory = 'All';
  final List<MenuItem> cart = [];

  final List<String> categories = [
    'All',
    'Coffee',
    'Matcha',
    'Frappe',
    'Pastry',
  ];

  List<MenuItem> get filteredItems {
    if (selectedCategory == 'All') {
      return menuItems;
    }

    return menuItems
        .where((item) => item.category == selectedCategory)
        .toList();
  }

  double get totalPrice {
    return cart.fold(0, (sum, item) => sum + item.price);
  }

  void addToCart(MenuItem item) {
    setState(() {
      cart.add(item);
    });

    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text('${item.name} added to your cart!'),
        duration: const Duration(seconds: 1),
      ),
    );
  }

  void showCart() {
    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      builder: (context) {
        return StatefulBuilder(
          builder: (context, updateSheet) {
            return Padding(
              padding: const EdgeInsets.all(20),
              child: SafeArea(
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    const Text(
                      'Your Order 🛍️',
                      style: TextStyle(
                        fontSize: 23,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                    const SizedBox(height: 15),
                    if (cart.isEmpty)
                      const Padding(
                        padding: EdgeInsets.all(25),
                        child: Text('Your cart is empty.'),
                      )
                    else
                      ...cart.asMap().entries.map((entry) {
                        final index = entry.key;
                        final item = entry.value;

                        return ListTile(
                          leading: Text(
                            item.emoji,
                            style: const TextStyle(fontSize: 28),
                          ),
                          title: Text(item.name),
                          subtitle: Text('₱${item.price.toStringAsFixed(2)}'),
                          trailing: IconButton(
                            icon: const Icon(Icons.delete_outline),
                            onPressed: () {
                              setState(() => cart.removeAt(index));
                              updateSheet(() {});
                            },
                          ),
                        );
                      }),
                    const Divider(),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      children: [
                        const Text(
                          'Total',
                          style: TextStyle(
                            fontSize: 19,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        Text(
                          '₱${totalPrice.toStringAsFixed(2)}',
                          style: const TextStyle(
                            fontSize: 19,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      ],
                    ),
                    const SizedBox(height: 15),
                    SizedBox(
                      width: double.infinity,
                      child: FilledButton(
                        onPressed: cart.isEmpty
                            ? null
                            : () {
                                setState(() => cart.clear());
                                Navigator.pop(context);
                                ScaffoldMessenger.of(this.context).showSnackBar(
                                  const SnackBar(
                                    content: Text(
                                      'Thank you for visiting Brew & Bloom!',
                                    ),
                                  ),
                                );
                              },
                        child: const Text('Place Order'),
                      ),
                    ),
                  ],
                ),
              ),
            );
          },
        );
      },
    );
  }

  void showDetails(MenuItem item) {
    showDialog(
      context: context,
      builder: (context) {
        return AlertDialog(
          content: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(item.emoji, style: const TextStyle(fontSize: 65)),
              const SizedBox(height: 10),
              Text(
                item.name,
                style: const TextStyle(
                  fontSize: 21,
                  fontWeight: FontWeight.bold,
                ),
                textAlign: TextAlign.center,
              ),
              const SizedBox(height: 8),
              Text(item.description),
              const SizedBox(height: 10),
              Text(
                '₱${item.price.toStringAsFixed(2)}',
                style: const TextStyle(
                  fontSize: 20,
                  fontWeight: FontWeight.bold,
                ),
              ),
            ],
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('Close'),
            ),
            FilledButton(
              onPressed: () {
                Navigator.pop(context);
                addToCart(item);
              },
              child: const Text('Add to Cart'),
            ),
          ],
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    final isWide = MediaQuery.of(context).size.width >= 600;

    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'Brew & Bloom ☕',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
        actions: [
          IconButton(
            tooltip: 'Change theme',
            onPressed: widget.onThemeChanged,
            icon: Icon(widget.isDark ? Icons.light_mode : Icons.dark_mode),
          ),
          Stack(
            children: [
              IconButton(
                onPressed: showCart,
                icon: const Icon(Icons.shopping_bag_outlined),
              ),
              if (cart.isNotEmpty)
                Positioned(
                  right: 5,
                  top: 5,
                  child: CircleAvatar(
                    radius: 9,
                    backgroundColor: Colors.red,
                    child: Text(
                      '${cart.length}',
                      style: const TextStyle(fontSize: 10, color: Colors.white),
                    ),
                  ),
                ),
            ],
          ),
        ],
      ),

      body: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Container(
            width: double.infinity,
            margin: const EdgeInsets.all(16),
            padding: const EdgeInsets.all(22),
            decoration: BoxDecoration(
              color: const Color(0xFFDCE6D3),
              borderRadius: BorderRadius.circular(20),
            ),
            child: const Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  'YOUR DAILY COFFEE FIX',
                  style: TextStyle(
                    color: Color(0xFF52684C),
                    fontSize: 12,
                    letterSpacing: 2,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(height: 10),
                Text(
                  'A little sip of\nhappiness. ☕',
                  style: TextStyle(
                    color: Color(0xFF34452E),
                    fontSize: 28,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(height: 8),
                Text(
                  'Freshly brewed, specially made for you.',
                  style: TextStyle(color: Color(0xFF52684C)),
                ),
              ],
            ),
          ),

          const Padding(
            padding: EdgeInsets.symmetric(horizontal: 18),
            child: Text(
              'Explore Our Menu',
              style: TextStyle(fontSize: 22, fontWeight: FontWeight.bold),
            ),
          ),

          const SizedBox(height: 12),

          SizedBox(
            height: 43,
            child: ListView(
              scrollDirection: Axis.horizontal,
              padding: const EdgeInsets.symmetric(horizontal: 12),
              children: categories.map((category) {
                final selected = selectedCategory == category;

                return Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 5),
                  child: ChoiceChip(
                    label: Text(category),
                    selected: selected,
                    onSelected: (_) {
                      setState(() => selectedCategory = category);
                    },
                  ),
                );
              }).toList(),
            ),
          ),

          const SizedBox(height: 12),

          Expanded(
            child: LayoutBuilder(
              builder: (context, constraints) {
                if (isWide) {
                  final columns = constraints.maxWidth >= 900 ? 3 : 2;

                  return GridView.builder(
                    padding: const EdgeInsets.all(16),
                    itemCount: filteredItems.length,
                    gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                      crossAxisCount: columns,
                      crossAxisSpacing: 14,
                      mainAxisSpacing: 14,
                      childAspectRatio: 1.35,
                    ),
                    itemBuilder: (context, index) {
                      return menuCard(filteredItems[index]);
                    },
                  );
                }

                return ListView.builder(
                  padding: const EdgeInsets.symmetric(horizontal: 16),
                  itemCount: filteredItems.length,
                  itemBuilder: (context, index) {
                    return menuCard(filteredItems[index]);
                  },
                );
              },
            ),
          ),
        ],
      ),

      bottomNavigationBar: Container(
        padding: const EdgeInsets.all(15),
        color: Theme.of(context).colorScheme.surface,
        child: const Text(
          'Brew & Bloom Café  •  Made with love ♡',
          textAlign: TextAlign.center,
          style: TextStyle(fontWeight: FontWeight.w500),
        ),
      ),
    );
  }

  Widget menuCard(MenuItem item) {
    return Card(
      elevation: 2,
      margin: const EdgeInsets.only(bottom: 12),
      clipBehavior: Clip.antiAlias,
      child: InkWell(
        onTap: () => showDetails(item),
        child: Padding(
          padding: const EdgeInsets.all(15),
          child: Row(
            children: [
              Container(
                width: 65,
                height: 65,
                decoration: BoxDecoration(
                  color: const Color(0xFFE7EBDD),
                  borderRadius: BorderRadius.circular(15),
                ),
                alignment: Alignment.center,
                child: Text(item.emoji, style: const TextStyle(fontSize: 34)),
              ),
              const SizedBox(width: 14),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Text(
                      item.name,
                      style: const TextStyle(
                        fontWeight: FontWeight.bold,
                        fontSize: 15,
                      ),
                    ),
                    const SizedBox(height: 4),
                    Text(
                      item.category,
                      style: TextStyle(
                        color: Theme.of(context).colorScheme.primary,
                        fontSize: 12,
                      ),
                    ),
                    const SizedBox(height: 5),
                    Text(
                      '₱${item.price.toStringAsFixed(2)}',
                      style: const TextStyle(
                        fontWeight: FontWeight.bold,
                        fontSize: 14,
                      ),
                    ),
                  ],
                ),
              ),
              IconButton(
                tooltip: 'Add ${item.name} to cart',
                onPressed: () => addToCart(item),
                icon: const Icon(Icons.add_circle_outline),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
