# Parcel-Plus-SQL-ERD-code
CREATE SCHEMA IF NOT EXISTS parcelplus;
SET search_path TO parcelplus;

-- USERS
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username TEXT UNIQUE NOT NULL,
    email TEXT UNIQUE NOT NULL,
    role TEXT DEFAULT 'User',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- SUPPLIERS
CREATE TABLE suppliers (
    supplier_id SERIAL PRIMARY KEY,
    name TEXT,
    location TEXT,
    certification_status TEXT
);

-- PRODUCTS
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name TEXT,
    sku TEXT UNIQUE,
    description TEXT,
    supplier_id INT REFERENCES suppliers(supplier_id)
);

-- ORDERS
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_number TEXT UNIQUE,
    user_id INT REFERENCES users(user_id),
    product_id INT REFERENCES products(product_id),
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status TEXT DEFAULT 'Placed'
);

-- LOGISTICS PARTNERS (combines carriers + warehouses)
CREATE TABLE logistics_partners (
    partner_id SERIAL PRIMARY KEY,
    name TEXT,
    partner_type TEXT, -- 'Carrier', 'Warehouse', etc.
    location TEXT
);

-- SHIPMENTS ⭐
CREATE TABLE shipments (
    shipment_id SERIAL PRIMARY KEY,
    tracking_number TEXT UNIQUE NOT NULL,
    order_id INT REFERENCES orders(order_id),
    partner_id INT REFERENCES logistics_partners(partner_id),
    origin TEXT,
    destination TEXT,
    current_status TEXT DEFAULT 'Pending',
    estimated_delivery TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- SHIPMENT EVENTS ⭐ CORE TABLE
CREATE TABLE shipment_events (
    event_id SERIAL PRIMARY KEY,
    shipment_id INT REFERENCES shipments(shipment_id),
    partner_id INT REFERENCES logistics_partners(partner_id),
    location TEXT,
    description TEXT,
    event_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_exception BOOLEAN DEFAULT FALSE
);

-- ALERTS
CREATE TABLE alerts (
    alert_id SERIAL PRIMARY KEY,
    shipment_id INT REFERENCES shipments(shipment_id),
    severity TEXT,
    message TEXT,
    is_resolved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- NOTIFICATIONS
CREATE TABLE notifications (
    notification_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id),
    shipment_id INT REFERENCES shipments(shipment_id),
    message TEXT,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SET search_path TO parcelplus;

-- USERS
INSERT INTO users (username, email, role) VALUES
('admin_user', 'admin@parcelpulse.com', 'Admin'),
('daniel_c', 'daniel@example.com', 'User');

-- SUPPLIERS
INSERT INTO suppliers (name, location, certification_status) VALUES
('Prime Silicon Sourcing', 'Shenzhen, China', 'ISO-9001'),
('EcoMetals Inc', 'Perth, Australia', 'FairTrade Certified');

-- PRODUCTS
INSERT INTO products (name, sku, description, supplier_id) VALUES
('Quantum Processor X1', 'QPX1-009', 'High performance quantum computing chip', 1),
('Widget Pro Max', 'WPM-2026', 'Flagship consumer widget', 2);

-- ORDERS
INSERT INTO orders (order_number, user_id, product_id, status) VALUES
('ORD-100293', 2, 1, 'Shipped'),
('ORD-100451', 2, 2, 'In Transit');

-- LOGISTICS PARTNERS
INSERT INTO logistics_partners (name, partner_type, location) VALUES
('Shenzhen Export Hub', 'Warehouse', 'Shenzhen Port, China'),
('Oceanic Freight Ltd', 'Carrier', 'Pacific Ocean'),
('Los Angeles Port', 'Warehouse', 'Los Angeles, USA'),
('AirSpeed Express', 'Carrier', 'Global Air Network');

-- SHIPMENTS
INSERT INTO shipments (tracking_number, order_id, partner_id, origin, destination, current_status, estimated_delivery) VALUES
('TRK-100293', 1, 1, 'Shenzhen, China', 'New York, NY', 'Delayed', '2026-04-20 12:00:00'),
('TRK-100451', 2, 4, 'Los Angeles, USA', 'Austin, TX', 'In Transit', '2026-04-14 15:00:00');

-- SHIPMENT EVENTS ⭐ (timeline)
INSERT INTO shipment_events (shipment_id, partner_id, location, description, event_time, is_exception) VALUES
(1, 1, 'Shenzhen Export Hub', 'Package received at origin facility.', '2026-03-25 08:30:00', FALSE),
(1, 2, 'Shenzhen Port', 'Loaded onto Oceanic Freight container ship.', '2026-03-27 14:00:00', FALSE),
(1, 2, 'Pacific Ocean', 'In transit across Pacific Ocean.', '2026-04-05 10:00:00', FALSE),
(1, 3, 'Los Angeles Port', 'Arrived at destination port, pending customs clearance.', '2026-04-12 09:15:00', TRUE),

(2, 4, 'Los Angeles Airport', 'Departed via AirSpeed Express.', '2026-04-10 07:00:00', FALSE),
(2, 4, 'Dallas Hub', 'Arrived at regional distribution hub.', '2026-04-12 11:00:00', FALSE);

-- ALERTS
INSERT INTO alerts (shipment_id, severity, message, is_resolved) VALUES
(1, 'Warning', 'Customs clearance delayed due to high volume at port.', FALSE);

-- NOTIFICATIONS
INSERT INTO notifications (user_id, shipment_id, message, is_read) VALUES
(2, 1, 'Your shipment is delayed due to customs processing.', FALSE),
(2, 2, 'Your package is in transit and on schedule.', FALSE);
