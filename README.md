<p align="center">
  <img src="assets/images/logo.png" alt="CropShop logo" width="128">
</p>

<h1 align="center">CropShop Admin</h1>

Manage the catalog for the [CropShop storefront](https://github.com/shenmareparas/CropShop) and review incoming orders from a Flutter dashboard.

> **Access control**
> The app opens directly to the dashboard. Use an isolated development project with sample data. Before connecting to a live store, add administrator sign-in and enforce admin permissions in Firestore and Storage rules.

## Dashboard guide

| Task | How to do it |
| --- | --- |
| Add a product | Choose a photo, enter the title, description, price and quantity, then select Vegetables, Fruits, Dairy or Seeds. |
| Edit a listing | Search the catalog and tap a product to open its prefilled form. Update the details or replace the photo. |
| Review orders | Open the orders screen to see items submitted through the storefront. Each cart item appears as a separate record. |

## Run on Android

Use Flutter 3.35 or later with Dart 3.9 or later, the Android SDK and a connected device or emulator. These versions reflect the checked-in [lockfile](pubspec.lock).

```sh
git clone https://github.com/shenmareparas/CropShop-Admin.git
cd CropShop-Admin
flutter pub get
```

1. Create a Firebase development project or use the same one as the companion app. Enable Cloud Firestore and Cloud Storage.
2. Register an Android app with the package name `com.example.cropshop_admin`. Each CropShop app needs its own registration in the shared project.
3. Replace the bundled `android/app/google-services.json` locally with the file for this registration. Keep your local configuration out of commits.
4. Run `flutter run` with your Android device selected.

## Try the two apps together

1. In the [product form](lib/screens/edit_upload_product_form.dart), create a test listing with a photo and a numeric price.
2. Open the storefront against the same Firebase project and search for the listing. Place a test order.
3. Open the [orders screen](lib/screens/inner_screens/orders/orders_screen.dart) and check the quantity and total.

## Data shared with the storefront

| Location | What the dashboard uses it for |
| --- | --- |
| Firestore `products` | The [product provider](lib/providers/product_provider.dart) reads the catalog. The product form writes new listings and edits. |
| Storage `productsImages/` | Product photos are stored by product ID. Each listing holds the image URL. |
| Firestore `ordersAdvanced` | The [order provider](lib/providers/order_provider.dart) reads the records created at checkout. |

Both apps match category names as strings. When adding a category, update [the dashboard list](lib/consts/app_constants.dart) and [the storefront list](https://github.com/shenmareparas/CropShop/blob/main/lib/consts/app_constants.dart) together.

## License

[MIT](LICENSE)
