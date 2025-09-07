# Neemrita-
import express from "express";
import fetch from "node-fetch";
import mongoose from "mongoose";
import dotenv from "dotenv";
import Order from "./models/Order.js";

dotenv.config();
const app = express();
app.use(express.json());

let shiprocketToken = null;
let tokenExpiry = null;

// 🔹 Authenticate with Shiprocket
async function shiprocketAuth() {
  if (shiprocketToken && tokenExpiry > Date.now()) {
      return shiprocketToken;
        }

          const res = await fetch("https://apiv2.shiprocket.in/v1/external/auth/login", {
              method: "POST",
                  headers: { "Content-Type": "application/json" },
                      body: JSON.stringify({
                            email: process.env.SHIPROCKET_EMAIL,
                                  password: process.env.SHIPROCKET_PASSWORD,
                                      }),
                                        });

                                          const data = await res.json();
                                            if (!data.token) throw new Error("Shiprocket auth failed");
                                              shiprocketToken = data.token;
                                                tokenExpiry = Date.now() + 9 * 60 * 1000; // 9 min valid
                                                  return shiprocketToken;
                                                  }

                                                  // 🔹 Check serviceability
                                                  app.post("/api/serviceability", async (req, res) => {
                                                    try {
                                                        const { pickup_postcode = "110001", delivery_postcode, cod = 1, weight = 0.5 } = req.body;
                                                            const token = await shiprocketAuth();

                                                                const response = await fetch(
                                                                      `https://apiv2.shiprocket.in/v1/external/courier/serviceability/?pickup_postcode=${pickup_postcode}&delivery_postcode=${delivery_postcode}&cod=${cod}&weight=${weight}`,
                                                                            { headers: { Authorization: `Bearer ${token}` } }
                                                                                );

                                                                                    const data = await response.json();
                                                                                        res.json(data);
                                                                                          } catch (err) {
                                                                                              res.status(500).json({ error: err.message });
                                                                                                }
                                                                                                });

                                                                                                // 🔹 Create order
                                                                                                app.post("/api/create-order", async (req, res) => {
                                                                                                  try {
                                                                                                      const { product, qty, pincode, cod } = req.body;
                                                                                                          const token = await shiprocketAuth();

                                                                                                              const payload = {
                                                                                                                    order_id: "Neemrita_" + Date.now(),
                                                                                                                          order_date: new Date(),
                                                                                                                                pickup_location: "Primary",
                                                                                                                                      billing_customer_name: "Test Customer",
                                                                                                                                            billing_address: "123 Street",
                                                                                                                                                  billing_city: "Delhi",
                                                                                                                                                        billing_pincode: pincode,
                                                                                                                                                              billing_state: "Delhi",
                                                                                                                                                                    billing_country: "India",
                                                                                                                                                                          billing_phone: "9999999999",
                                                                                                                                                                                order_items: [
                                                                                                                                                                                        {
                                                                                                                                                                                                  name: product,
                                                                                                                                                                                                            sku: "Neemrita-" + product,
                                                                                                                                                                                                                      units: qty,
                                                                                                                                                                                                                                selling_price: 199,
                                                                                                                                                                                                                                        },
                                                                                                                                                                                                                                              ],
                                                                                                                                                                                                                                                    payment_method: cod ? "COD" : "Prepaid",
                                                                                                                                                                                                                                                          sub_total: 199 * qty,
                                                                                                                                                                                                                                                                length: 10,
                                                                                                                                                                                                                                                                      breadth: 10,
                                                                                                                                                                                                                                                                            height: 10,
                                                                                                                                                                                                                                                                                  weight: 0.5,
                                                                                                                                                                                                                                                                                      };

                                                                                                                                                                                                                                                                                          const response = await fetch("https://apiv2.shiprocket.in/v1/external/orders/create/adhoc", {
                                                                                                                                                                                                                                                                                                method: "POST",
                                                                                                                                                                                                                                                                                                      headers: {
                                                                                                                                                                                                                                                                                                              "Content-Type": "application/json",
                                                                                                                                                                                                                                                                                                                      Authorization: `Bearer ${token}`,
                                                                                                                                                                                                                                                                                                                            },
                                                                                                                                                                                                                                                                                                                                  body: JSON.stringify(payload),
                                                                                                                                                                                                                                                                                                                                      });

                                                                                                                                                                                                                                                                                                                                          const data = await response.json();

                                                                                                                                                                                                                                                                                                                                              // Save in DB
                                                                                                                                                                                                                                                                                                                                                  const order = new Order({
                                                                                                                                                                                                                                                                                                                                                        product,
                                                                                                                                                                                                                                                                                                                                                              qty,
                                                                                                                                                                                                                                                                                                                                                                    pincode,
                                                                                                                                                                                                                                                                                                                                                                          courier: data?.courier_company_id || "Shiprocket",
                                                                                                                                                                                                                                                                                                                                                                                status: data?.status || "Created",
                                                                                                                                                                                                                                                                                                                                                                                    });
                                                                                                                                                                                                                                                                                                                                                                                        await order.save();

                                                                                                                                                                                                                                                                                                                                                                                            res.json({ success: true, order: data });
                                                                                                                                                                                                                                                                                                                                                                                              } catch (err) {
                                                                                                                                                                                                                                                                                                                                                                                                  res.status(500).json({ error: err.message });
                                                                                                                                                                                                                                                                                                                                                                                                    }
                                                                                                                                                                                                                                                                                                                                                                                                    });

                                                                                                                                                                                                                                                                                                                                                                                                    // 🔹 DB connect + start server
                                                                                                                                                                                                                                                                                                                                                                                                    mongoose
                                                                                                                                                                                                                                                                                                                                                                                                      .connect(process.env.MONGO_URI)
                                                                                                                                                                                                                                                                                                                                                                                                        .then(() => {
                                                                                                                                                                                                                                                                                                                                                                                                            app.listen(process.env.PORT || 5000, () => {
                                                                                                                                                                                                                                                                                                                                                                                                                  console.log("✅ Server running with Shiprocket API connected");
                                                                                                                                                                                                                                                                                                                                                                                                                      });
                                                                                                                                                                                                                                                                                                                                                                                                                        })
                                                                                                                                                                                                                                                                                                                                                                                                                          .catch((err) => console.error("MongoDB error:", err));