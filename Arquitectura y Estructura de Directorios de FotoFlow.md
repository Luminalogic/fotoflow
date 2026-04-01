fotoflow/  
├── backend/  
│ ├── server.js  
│ ├── package.json  
│ ├── .env  
│ ├── models/  
│ ├── routes/  
│ └── utils/  
├── frontend/  
│ ├── src/  
│ │ ├── components/  
│ │ ├── pages/  
│ │ └── App.js  
│ └── package.json  
└── README.md  
{  
"name": "fotoflow-backend",  
"version": "1.0.0",  
"description": "Micro SaaS for photographers",  
"main": "server.js",  
"scripts": {  
"start": "node server.js",  
"dev": "nodemon server.js"  
},  
"dependencies": {  
"express": "^4.18.2",  
"pg": "^8.11.3",  
"dotenv": "^16.3.1",  
"cors": "^2.8.5",  
"bcrypt": "^5.1.1",  
"jsonwebtoken": "^9.0.2",  
"stripe": "^14.12.0",  
"nodemailer": "^6.9.7",  
"multer": "^1.4.5-lts.1",  
"pdfkit": "^0.14.0",  
"express-validator": "^7.0.1"  
}  
}  
const express \= require('express');  
const cors \= require('cors');  
const dotenv \= require('dotenv');  
const { Pool } \= require('pg');  
const authRoutes \= require('./routes/auth');  
const projectRoutes \= require('./routes/projects');  
const quoteRoutes \= require('./routes/quotes');  
const invoiceRoutes \= require('./routes/invoices');  
const stripeRoutes \= require('./routes/stripe');  
const analyticsRoutes \= require('./routes/analytics');  
dotenv.config();  
const app \= express();  
const PORT \= process.env.PORT || 5000;  
// Middleware  
app.use(cors());  
app.use(express.json());  
// Conexión a PostgreSQL  
const pool \= new Pool({  
user: process.env.DB\_USER,  
host: process.env.DB\_HOST,  
database: process.env.DB\_NAME,  
password: process.env.DB\_PASSWORD,  
port: process.env.DB\_PORT,  
});  
// Verificar conexión DB  
pool.connect((err, client, release) \=\> {  
if (err) {  
console.error('Error conectando a PostgreSQL:', err);  
} else {  
console.log('✅ Conectado a PostgreSQL');  
release();  
}  
});  
// Rutas  
app.use('/api/auth', authRoutes);  
app.use('/api/projects', projectRoutes);  
app.use('/api/quotes', quoteRoutes);  
app.use('/api/invoices', invoiceRoutes);  
app.use('/api/stripe', stripeRoutes);  
app.use('/api/analytics', analyticsRoutes);  
// Ruta de prueba  
app.get('/', (req, res) \=\> {  
res.json({  
message: 'FotoFlow API Running',  
version: '1.0.0',  
endpoints: '/api/auth', '/api/projects', '/api/quotes', '/api/invoices'  
});  
});  
app.listen(PORT, () \=\> {  
console.log(🚀 Servidor corriendo en http://localhost:${PORT});  
});

# Database

DB\_USER=postgres  
DB\_HOST=localhost  
DB\_NAME=fotoflow\_db  
DB\_PASSWORD=your\_password  
DB\_PORT=5432

# JWT

JWT\_SECRET=your\_jwt\_secret\_key\_here\_change\_in\_production  
JWT\_EXPIRES\_IN=7d

# Stripe

STRIPE\_SECRET\_KEY=sk\_test\_...  
STRIPE\_WEBHOOK\_SECRET=whsec\_...  
STRIPE\_PRICE\_BASIC=price\_basic\_monthly  
STRIPE\_PRICE\_PRO=price\_pro\_monthly

# Email (para recordatorios)

EMAIL\_HOST=smtp.gmail.com  
EMAIL\_PORT=587  
EMAIL\_USER=your\_email@gmail.com  
EMAIL\_PASSWORD=your\_app\_password

# App

NODE\_ENV=development  
FRONTEND\_URL=http://localhost:3000  
\-- 1\. Tabla usuarios (fotógrafos)  
CREATE TABLE users (  
id SERIAL PRIMARY KEY,  
email VARCHAR(255) UNIQUE NOT NULL,  
password\_hash VARCHAR(255) NOT NULL,  
full\_name VARCHAR(255) NOT NULL,  
business\_name VARCHAR(255),  
phone VARCHAR(50),  
plan VARCHAR(20) DEFAULT 'trial', \-- trial, basic, pro  
stripe\_customer\_id VARCHAR(255),  
stripe\_subscription\_id VARCHAR(255),  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP,  
updated\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 2\. Tabla clientes  
CREATE TABLE clients (  
id SERIAL PRIMARY KEY,  
photographer\_id INTEGER REFERENCES users(id) ON DELETE CASCADE,  
name VARCHAR(255) NOT NULL,  
email VARCHAR(255),  
phone VARCHAR(50),  
address TEXT,  
notes TEXT,  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 3\. Tabla proyectos (bodas/eventos)  
CREATE TABLE projects (  
id SERIAL PRIMARY KEY,  
photographer\_id INTEGER REFERENCES users(id) ON DELETE CASCADE,  
client\_id INTEGER REFERENCES clients(id) ON DELETE CASCADE,  
title VARCHAR(255) NOT NULL,  
event\_type VARCHAR(50) NOT NULL, \-- wedding, corporate, portrait, etc.  
event\_date DATE,  
location VARCHAR(500),  
status VARCHAR(50) DEFAULT 'pending', \-- pending, confirmed, completed, cancelled  
total\_amount DECIMAL(10,2),  
amount\_paid DECIMAL(10,2) DEFAULT 0,  
stress\_level INTEGER, \-- 1-5  
notes TEXT,  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP,  
updated\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 4\. Tabla presupuestos  
CREATE TABLE quotes (  
id SERIAL PRIMARY KEY,  
project\_id INTEGER REFERENCES projects(id) ON DELETE CASCADE,  
quote\_number VARCHAR(50) UNIQUE NOT NULL,  
items JSONB NOT NULL,  
subtotal DECIMAL(10,2) NOT NULL,  
tax\_rate DECIMAL(5,2) DEFAULT 21.00,  
tax\_amount DECIMAL(10,2) NOT NULL,  
total\_amount DECIMAL(10,2) NOT NULL,  
valid\_until DATE,  
status VARCHAR(20) DEFAULT 'draft', \-- draft, sent, accepted, rejected  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 5\. Tabla contratos  
CREATE TABLE contracts (  
id SERIAL PRIMARY KEY,  
project\_id INTEGER REFERENCES projects(id) ON DELETE CASCADE,  
contract\_number VARCHAR(50) UNIQUE NOT NULL,  
template\_type VARCHAR(50) DEFAULT 'standard',  
content TEXT NOT NULL,  
signature\_data JSONB, \-- datos de firma digital  
signed\_at TIMESTAMP,  
pdf\_url VARCHAR(500),  
status VARCHAR(20) DEFAULT 'pending',  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 6\. Tabla galerías  
CREATE TABLE galleries (  
id SERIAL PRIMARY KEY,  
project\_id INTEGER REFERENCES projects(id) ON DELETE CASCADE,  
gallery\_code VARCHAR(100) UNIQUE NOT NULL,  
title VARCHAR(255),  
description TEXT,  
watermark\_enabled BOOLEAN DEFAULT true,  
is\_public BOOLEAN DEFAULT false,  
view\_count INTEGER DEFAULT 0,  
download\_count INTEGER DEFAULT 0,  
expires\_at DATE,  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 7\. Tabla imágenes de galerías  
CREATE TABLE gallery\_images (  
id SERIAL PRIMARY KEY,  
gallery\_id INTEGER REFERENCES galleries(id) ON DELETE CASCADE,  
image\_url VARCHAR(500) NOT NULL,  
thumbnail\_url VARCHAR(500),  
filename VARCHAR(255),  
file\_size INTEGER,  
uploaded\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 8\. Tabla facturas  
CREATE TABLE invoices (  
id SERIAL PRIMARY KEY,  
project\_id INTEGER REFERENCES projects(id) ON DELETE CASCADE,  
invoice\_number VARCHAR(50) UNIQUE NOT NULL,  
items JSONB NOT NULL,  
subtotal DECIMAL(10,2) NOT NULL,  
tax\_amount DECIMAL(10,2) NOT NULL,  
total\_amount DECIMAL(10,2) NOT NULL,  
amount\_paid DECIMAL(10,2) DEFAULT 0,  
due\_date DATE NOT NULL,  
status VARCHAR(20) DEFAULT 'pending', \-- pending, partial, paid, overdue  
stripe\_payment\_intent\_id VARCHAR(255),  
paid\_at TIMESTAMP,  
reminder\_sent BOOLEAN DEFAULT false,  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 9\. Tabla análisis (para plan pro)  
CREATE TABLE analytics (  
id SERIAL PRIMARY KEY,  
photographer\_id INTEGER REFERENCES users(id) ON DELETE CASCADE,  
metric\_name VARCHAR(100) NOT NULL,  
metric\_value JSONB NOT NULL,  
period DATE NOT NULL,  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- 10\. Tabla pagos  
CREATE TABLE payments (  
id SERIAL PRIMARY KEY,  
photographer\_id INTEGER REFERENCES users(id) ON DELETE CASCADE,  
stripe\_payment\_id VARCHAR(255) UNIQUE NOT NULL,  
amount DECIMAL(10,2) NOT NULL,  
currency VARCHAR(3) DEFAULT 'EUR',  
status VARCHAR(50) NOT NULL,  
description TEXT,  
metadata JSONB,  
created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP  
);  
\-- Índices para mejor rendimiento  
CREATE INDEX idx\_projects\_photographer ON projects(photographer\_id);  
CREATE INDEX idx\_projects\_status ON projects(status);  
CREATE INDEX idx\_invoices\_status ON invoices(status);  
CREATE INDEX idx\_invoices\_due\_date ON invoices(due\_date);  
CREATE INDEX idx\_analytics\_photographer ON analytics(photographer\_id);  
const pool \= require('../config/database');  
class User {  
static async create(userData) {  
const { email, password\_hash, full\_name, business\_name, phone } \= userData;  
const query \= \`  
INSERT INTO users (email, password\_hash, full\_name, business\_name, phone)  
VALUES ($1, $2, $3, $4, $5)  
RETURNING id, email, full\_name, business\_name, phone, plan, created\_at  
\`;  
const values \= email, password\_hash, full\_name, business\_name, phone;  
const result \= await pool.query(query, values);  
return result.rows0;  
}  
static async findByEmail(email) {  
const query \= 'SELECT \* FROM users WHERE email \= $1';  
const result \= await pool.query(query, email);  
return result.rows0;  
}  
static async findById(id) {  
const query \= 'SELECT \* FROM users WHERE id \= $1';  
const result \= await pool.query(query, id);  
return result.rows0;  
}  
static async updatePlan(userId, plan, stripeData \= {}) {  
const query \= \`  
UPDATE users  
SET plan \= $1,  
stripe\_customer\_id \= COALESCE($2, stripe\_customer\_id),  
stripe\_subscription\_id \= COALESCE($3, stripe\_subscription\_id),  
updated\_at \= CURRENT\_TIMESTAMP  
WHERE id \= $4  
RETURNING \*  
\`;  
const values \= \[  
plan,  
stripeData.customerId,  
stripeData.subscriptionId,  
userId  
\];  
const result \= await pool.query(query, values);  
return result.rows0;  
}  
static async getDashboardStats(userId) {  
const query \= \`  
SELECT  
(SELECT COUNT(\*) FROM projects WHERE photographer\_id \= $1) as total\_projects,  
(SELECT COUNT(\*) FROM invoices WHERE project\_id IN  
(SELECT id FROM projects WHERE photographer\_id \= $1) AND status \= 'paid') as paid\_invoices,  
(SELECT COALESCE(SUM(total\_amount), 0\) FROM invoices  
WHERE project\_id IN (SELECT id FROM projects WHERE photographer\_id \= $1)  
AND status \= 'paid') as total\_revenue,  
(SELECT COUNT(\*) FROM clients WHERE photographer\_id \= $1) as total\_clients  
\`;  
const result \= await pool.query(query, userId);  
return result.rows0;  
}  
}  
module.exports \= User;  
const express \= require('express');  
const bcrypt \= require('bcrypt');  
const jwt \= require('jsonwebtoken');  
const { body, validationResult } \= require('express-validator');  
const User \= require('../models/User');  
const router \= express.Router();  
// Registro de fotógrafo  
router.post('/register', \[  
body('email').isEmail().normalizeEmail(),  
body('password').isLength({ min: 6 }),  
body('full\_name').notEmpty().trim(),  
\], async (req, res) \=\> {  
try {  
const errors \= validationResult(req);  
if (\!errors.isEmpty()) {  
return res.status(400).json({ errors: errors.array() });  
}  
const { email, password, full\_name, business\_name, phone } \= req.body;  
// Verificar si usuario ya existe  
const existingUser \= await User.findByEmail(email);  
if (existingUser) {  
return res.status(400).json({ error: 'El email ya está registrado' });  
}  
// Hash de la contraseña  
const saltRounds \= 10;  
const password\_hash \= await bcrypt.hash(password, saltRounds);  
// Crear usuario  
const userData \= {  
email,  
password\_hash,  
full\_name,  
business\_name: business\_name || ${full\_name} Photography,  
phone: phone || ''  
};  
const user \= await User.create(userData);  
// Generar JWT token  
const token \= jwt.sign(  
{ userId: user.id, email: user.email },  
process.env.JWT\_SECRET,  
{ expiresIn: process.env.JWT\_EXPIRES\_IN }  
);  
res.status(201).json({  
message: 'Usuario registrado exitosamente',  
user: {  
id: user.id,  
email: user.email,  
full\_name: user.full\_name,  
business\_name: user.business\_name,  
plan: user.plan  
},  
token  
});  
} catch (error) {  
console.error('Error en registro:', error);  
res.status(500).json({ error: 'Error interno del servidor' });  
}  
});  
// Login  
router.post('/login', \[  
body('email').isEmail().normalizeEmail(),  
body('password').notEmpty()  
\], async (req, res) \=\> {  
try {  
const errors \= validationResult(req);  
if (\!errors.isEmpty()) {  
return res.status(400).json({ errors: errors.array() });  
}  
const { email, password } \= req.body;  
// Buscar usuario  
const user \= await User.findByEmail(email);  
if (\!user) {  
return res.status(401).json({ error: 'Credenciales inválidas' });  
}  
// Verificar contraseña  
const validPassword \= await bcrypt.compare(password, user.password\_hash);  
if (\!validPassword) {  
return res.status(401).json({ error: 'Credenciales inválidas' });  
}  
// Generar JWT token  
const token \= jwt.sign(  
{ userId: user.id, email: user.email },  
process.env.JWT\_SECRET,  
{ expiresIn: process.env.JWT\_EXPIRES\_IN }  
);  
res.json({  
message: 'Login exitoso',  
user: {  
id: user.id,  
email: user.email,  
full\_name: user.full\_name,  
business\_name: user.business\_name,  
plan: user.plan  
},  
token  
});  
} catch (error) {  
console.error('Error en login:', error);  
res.status(500).json({ error: 'Error interno del servidor' });  
}  
});  
// Middleware de autenticación  
const authenticateToken \= (req, res, next) \=\> {  
const authHeader \= req.headers'authorization';  
const token \= authHeader && authHeader.split(' ')1;  
if (\!token) {  
return res.status(401).json({ error: 'Token no proporcionado' });  
}  
jwt.verify(token, process.env.JWT\_SECRET, (err, user) \=\> {  
if (err) {  
return res.status(403).json({ error: 'Token inválido' });  
}  
req.user \= user;  
next();  
});  
};  
// Ruta protegida \- Perfil de usuario  
router.get('/profile', authenticateToken, async (req, res) \=\> {  
try {  
const user \= await User.findById(req.user.userId);  
if (\!user) {  
return res.status(404).json({ error: 'Usuario no encontrado' });  
}  
// Eliminar información sensible  
const { password\_hash, ...userData } \= user;  
res.json(userData);  
} catch (error) {  
console.error('Error obteniendo perfil:', error);  
res.status(500).json({ error: 'Error interno del servidor' });  
}  
});  
module.exports \= router;  
const express \= require('express');  
const PDFDocument \= require('pdfkit');  
const pool \= require('../config/database');  
const authenticateToken \= require('../middleware/auth');  
const router \= express.Router();  
// Generar un nuevo presupuesto  
router.post('/generate', authenticateToken, async (req, res) \=\> {  
try {  
const { project\_id, items, valid\_days \= 30 } \= req.body;  
const photographer\_id \= req.user.userId;  
// Generar número de presupuesto único  
const quoteNumber \= QT-${Date.now()}-${Math.floor(Math.random() \* 1000)};  
// Calcular totales  
const subtotal \= items.reduce((sum, item) \=\> sum \+ (item.price \* item.quantity), 0);  
const taxRate \= 0.21; // 21% IVA  
const taxAmount \= subtotal \* taxRate;  
const totalAmount \= subtotal \+ taxAmount;  
// Calcular fecha de validez  
:root {  
/\* Colores principales \- Profesional para fotógrafos \*/  
\--primary: \#667eea; /\* Azul profesional \*/  
\--primary-dark: \#5a67d8;  
\--secondary: \#f56565; /\* Rojo suave para alertas \*/  
\--accent: \#38b2ac; /\* Verde azulado para éxito \*/  
/\* Colores neutros \*/  
\--gray-50: \#f9fafb;  
\--gray-100: \#f3f4f6;  
\--gray-200: \#e5e7eb;  
\--gray-300: \#d1d5db;  
\--gray-400: \#9ca3af;  
\--gray-500: \#6b7280;  
\--gray-600: \#4b5563;  
\--gray-700: \#374151;  
\--gray-800: \#1f2937;  
\--gray-900: \#111827;  
/\* Colores semánticos \*/  
\--success: \#10b981;  
\--warning: \#f59e0b;  
\--error: \#ef4444;  
\--info: \#3b82f6;  
/\* Fondo \*/  
\--bg-primary: \#ffffff;  
\--bg-secondary: \#f8fafc;  
\--bg-sidebar: \#1e293b;  
/\* Sombra \*/  
\--shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);  
\--shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px \-1px rgb(0 0 0 / 0.1);  
\--shadow-md: 0 4px 6px \-1px rgb(0 0 0 / 0.1), 0 2px 4px \-2px rgb(0 0 0 / 0.1);  
\--shadow-lg: 0 10px 15px \-3px rgb(0 0 0 / 0.1), 0 4px 6px \-4px rgb(0 0 0 / 0.1);  
}  
:root {  
/\* Fuente principal \- moderna y legible \*/  
\--font-family: 'Inter', \-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;  
\--font-mono: 'SF Mono', Monaco, 'Courier New', monospace;  
/\* Tamaños \*/  
\--text-xs: 0.75rem; /\* 12px \*/  
\--text-sm: 0.875rem; /\* 14px \*/  
\--text-base: 1rem; /\* 16px \*/  
\--text-lg: 1.125rem; /\* 18px \*/  
\--text-xl: 1.25rem; /\* 20px \*/  
\--text-2xl: 1.5rem; /\* 24px \*/  
\--text-3xl: 1.875rem; /\* 30px \*/  
\--text-4xl: 2.25rem; /\* 36px \*/  
/\* Pesos \*/  
\--font-light: 300;  
\--font-normal: 400;  
\--font-medium: 500;  
\--font-semibold: 600;  
\--font-bold: 700;  
}  
// components/UICard.jsx  
import React from 'react';  
const UICard \= ({  
children,  
className \= '',  
padding \= 'p-6',  
shadow \= 'shadow',  
border \= 'border border-gray-200',  
hover \= 'hover:shadow-md transition-shadow duration-200'  
}) \=\> {  
return (  
bg-white rounded-xl ${padding} ${shadow} ${border} ${hover} ${className}  
\`}\>  
{children}  
);  
};  
export const CardHeader \= ({ title, subtitle, action }) \=\> (  
{subtitle && {subtitle}}  
{action && {action}}  
);  
export const CardContent \= ({ children, padding \= 'p-6' }) \=\> (  
);  
export default UICard;  
// components/UIButton.jsx  
import React from 'react';  
const UIButton \= ({  
children,  
variant \= 'primary', // primary, secondary, outline, danger, success  
size \= 'medium', // small, medium, large  
fullWidth \= false,  
disabled \= false,  
loading \= false,  
onClick,  
className \= '',  
...props  
}) \=\> {  
const baseStyles \= 'inline-flex items-center justify-center font-medium rounded-lg transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-primary-500 disabled:opacity-50 disabled:cursor-not-allowed';  
const variants \= {  
primary: 'bg-primary-600 text-white hover:bg-primary-700 border border-transparent',  
secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200 border border-transparent',  
outline: 'bg-transparent text-primary-600 border border-primary-600 hover:bg-primary-50',  
danger: 'bg-red-600 text-white hover:bg-red-700 border border-transparent',  
success: 'bg-green-600 text-white hover:bg-green-700 border border-transparent'  
};  
const sizes \= {  
small: 'px-3 py-1.5 text-sm',  
medium: 'px-4 py-2.5 text-base',  
large: 'px-6 py-3 text-lg'  
};  
return (  
\<button  
className={\`  
${baseStyles}  
${variantsvariant}  
${sizessize}  
${fullWidth ? 'w-full' : ''}  
${className}  
\`}  
disabled={disabled || loading}  
onClick={onClick}  
{...props}  
{loading ? (  
\<\>  
Cargando...  
\</\>  
) : children}  
);  
};  
export default UIButton;  
// components/UIBadge.jsx  
import React from 'react';  
const UIBadge \= ({  
children,  
variant \= 'default', // default, success, warning, error, info  
size \= 'medium',  
rounded \= 'full'  
}) \=\> {  
const baseStyles \= 'inline-flex items-center font-medium';  
const variants \= {  
default: 'bg-gray-100 text-gray-800',  
success: 'bg-green-100 text-green-800',  
warning: 'bg-yellow-100 text-yellow-800',  
error: 'bg-red-100 text-red-800',  
info: 'bg-blue-100 text-blue-800'  
};  
const sizes \= {  
small: 'px-2 py-0.5 text-xs',  
medium: 'px-2.5 py-0.5 text-sm',  
large: 'px-3 py-1 text-base'  
};  
const roundedStyles \= {  
full: 'rounded-full',  
md: 'rounded-md',  
lg: 'rounded-lg'  
};  
return (  
\<span className={\`  
${baseStyles}  
${variantsvariant}  
${sizessize}  
${roundedStylesrounded}  
\`}\>  
{children}  
);  
};  
export default UIBadge;  
// components/layout/Sidebar.jsx  
import React, { useState } from 'react';  
import {  
Home,  
Camera,  
FileText,  
Image,  
CreditCard,  
BarChart3,  
Settings,  
User,  
LogOut,  
ChevronLeft,  
ChevronRight  
} from 'lucide-react';  
const Sidebar \= () \=\> {  
const collapsed, setCollapsed \= useState(false);  
const menuItems \= \[  
{ id: 'dashboard', label: 'Dashboard', icon: \<Home size={20} /\>, active: true },  
{ id: 'projects', label: 'Proyectos', icon: \<Camera size={20} /\>, count: 12 },  
{ id: 'quotes', label: 'Presupuestos', icon: \<FileText size={20} /\>, count: 3 },  
{ id: 'galleries', label: 'Galerías', icon: \<Image size={20} /\> },  
{ id: 'invoices', label: 'Facturas', icon: \<CreditCard size={20} /\>, count: 2 },  
{ id: 'analytics', label: 'Análisis', icon: \<BarChart3 size={20} /\>, pro: true },  
{ id: 'clients', label: 'Clientes', icon: \<User size={20} /\> },  
{ id: 'settings', label: 'Configuración', icon: \<Settings size={20} /\> },  
\];  
return (  
bg-gray-900 text-white transition-all duration-300 flex flex-col  
${collapsed ? 'w-20' : 'w-64'}  
h-screen fixed left-0 top-0 z-40  
\`}\>  
{/\* Logo \*/}  
{\!collapsed && (  
\<Camera size={20} /\>  
FotoFlow  
)}  
{collapsed && (  
\<Camera size={20} /\>  
)}  
\<button  
onClick={() \=\> setCollapsed(\!collapsed)}  
className="p-1.5 hover:bg-gray-800 rounded-lg transition-colors"  
{collapsed ? \<ChevronRight size={20} /\> : \<ChevronLeft size={20} /\>}  
{/\* User Info \*/}  
{\!collapsed && (  
\<\>  
\<User size={20} /\>  
Ingresos este mes  
€2.850  
\</\>  
)}  
{collapsed && (  
\<User size={20} /\>  
)}  
{/\* Navigation Menu \*/}  
{menuItems.map((item) \=\> (  
\<a  
key={item.id}  
href={/${item.id}}  
className={\`  
flex items-center space-x-3 px-3 py-2.5 rounded-lg transition-colors  
${item.active ? 'bg-primary-600 text-white' : 'hover:bg-gray-800 text-gray-300'}  
${collapsed ? 'justify-center' : ''}  
relative  
\`}  
{item.icon}  
{\!collapsed && (  
\<\>  
{item.label}  
{item.count && (  
{item.count}  
)}  
{item.pro && (  
PRO  
)}  
\</\>  
)}  
))}  
{/\* Bottom Actions \*/}  
\<button className={\`  
flex items-center space-x-3 w-full px-3 py-2.5 rounded-lg  
hover:bg-gray-800 text-gray-300 transition-colors  
${collapsed ? 'justify-center' : ''}  
\`}\>  
\<LogOut size={20} /\>  
{\!collapsed && Cerrar sesión}  
);  
};  
export default Sidebar;  
// components/layout/MainLayout.jsx  
import React from 'react';  
import Sidebar from './Sidebar';  
import TopBar from './TopBar';  
const MainLayout \= ({ children }) \=\> {  
return (  
{children}  
);  
};  
export default MainLayout;  
// pages/Dashboard.jsx  
import React, { useState } from 'react';  
import {  
TrendingUp,  
Users,  
Euro,  
Calendar,  
ArrowUpRight,  
ArrowDownRight,  
MoreVertical,  
Download,  
Filter  
} from 'lucide-react';  
import UICard, { CardHeader, CardContent } from '../components/UICard';  
import UIButton from '../components/UIButton';  
import UIBadge from '../components/UIBadge';  
import RevenueChart from '../components/charts/RevenueChart';  
import ProjectStatusChart from '../components/charts/ProjectStatusChart';  
const Dashboard \= () \=\> {  
const timeFilter, setTimeFilter \= useState('month');  
// Stats Cards  
const stats \= \[  
{  
title: 'Ingresos del Mes',  
value: '€2.850',  
change: '+12.5%',  
trend: 'up',  
icon: ,  
color: 'text-green-600',  
bgColor: 'bg-green-50'  
},  
{  
title: 'Proyectos Activos',  
value: '8',  
change: '+2',  
trend: 'up',  
icon: ,  
color: 'text-blue-600',  
bgColor: 'bg-blue-50'  
},  
{  
title: 'Nuevos Clientes',  
value: '3',  
change: '-1',  
trend: 'down',  
icon: ,  
color: 'text-purple-600',  
bgColor: 'bg-purple-50'  
},  
{  
title: 'Conversión',  
value: '68%',  
change: '+8.2%',  
trend: 'up',  
icon: ,  
color: 'text-orange-600',  
bgColor: 'bg-orange-50'  
}  
\];  
// Recent Projects  
const recentProjects \= \[  
{  
id: 1,  
name: 'Boda Ana & Carlos',  
client: 'Ana Martínez',  
date: '15 Nov 2024',  
budget: '€1.850',  
status: 'active',  
statusColor: 'blue'  
},  
{  
id: 2,  
name: 'Evento Corporativo TechCorp',  
client: 'TechCorp SL',  
date: '10 Nov 2024',  
budget: '€1.200',  
status: 'pending',  
statusColor: 'yellow'  
},  
{  
id: 3,  
name: 'Sesión Retrato Familiar',  
client: 'Familia López',  
date: '5 Nov 2024',  
budget: '€450',  
status: 'completed',  
statusColor: 'green'  
},  
{  
id: 4,  
name: 'Boda Rural Montaña',  
client: 'Laura & David',  
date: '25 Oct 2024',  
budget: '€2.100',  
status: 'active',  
statusColor: 'blue'  
}  
\];  
// Upcoming  
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐  
│ users │ │ projects │ │ clients │  
├─────────────────┤ ├─────────────────┤ ├─────────────────┤  
│ id PK │◄─────┤ photographer\_id │ │ id PK │  
│ email │ │ client\_id ├─────►│ photographer\_id │  
│ password\_hash │ │ title │ │ name │  
│ full\_name │ │ event\_type │ │ email │  
│ business\_name │ │ event\_date │ │ phone │  
│ phone │ │ total\_amount │ │ address │  
│ plan │ │ status │ │ notes │  
│ stripe\_customer │ │ stress\_level │ │ created\_at │  
│ created\_at │ │ created\_at │ └─────────────────┘  
└─────────────────┘ └─────────────────┘  
│ │  
│ │  
▼ ▼  
┌─────────────────┐ ┌─────────────────┐  
│ analytics │ │ quotes │  
├─────────────────┤ ├─────────────────┤  
│ photographer\_id │ │ project\_id │  
│ metric\_name │ │ quote\_number │  
│ metric\_value │ │ items JSONB │  
│ period │ │ total\_amount │  
│ created\_at │ │ status │  
└─────────────────┘ └─────────────────┘  
│  
│  
▼  
┌─────────────────┐  
│ invoices │  
├─────────────────┤  
│ project\_id │  
│ invoice\_number │  
│ items JSONB │  
│ total\_amount │  
│ status │  
│ due\_date │  
└─────────────────┘  
CREATE TABLE users (  
\-- Identificación  
id SERIAL PRIMARY KEY,  
uuid UUID DEFAULT gen\_random\_uuid() UNIQUE NOT NULL,  
\-- Información personal  
email VARCHAR(255) UNIQUE NOT NULL,  
password\_hash VARCHAR(255) NOT NULL,  
full\_name VARCHAR(255) NOT NULL,  
business\_name VARCHAR(255),  
phone VARCHAR(50),  
avatar\_url VARCHAR(500),  
bio TEXT,  
\-- Configuración de negocio  
business\_type VARCHAR(100) DEFAULT 'photography',  
tax\_id VARCHAR(100), \-- NIF/CIF  
address TEXT,  
city VARCHAR(100),  
postal\_code VARCHAR(20),  
country VARCHAR(2) DEFAULT 'ES',  
currency VARCHAR(3) DEFAULT 'EUR',  
timezone VARCHAR(50) DEFAULT 'Europe/Madrid',  
language VARCHAR(2) DEFAULT 'es',  
\-- Suscripción y planes  
plan VARCHAR(20) DEFAULT 'trial', \-- trial, basic, pro, enterprise  
trial\_ends\_at TIMESTAMP DEFAULT (CURRENT\_TIMESTAMP \+ INTERVAL '14 days'),  
subscription\_status VARCHAR(20) DEFAULT 'active', \-- active, canceled, past\_due  
current\_period\_start TIMESTAMP,  
current\_period\_end TIMESTAMP,  
\-- Integración Stripe  
stripe\_customer\_id VARCHAR(255) UNIQUE,  
stripe\_subscription\_id VARCHAR(255) UNIQUE,  
stripe\_payment\_method\_id VARCHAR(255),  
\-- Configuración de la cuenta  
settings JSONB DEFAULT '{  
"email\_notifications": true,  
"payment\_reminders": true,  
"auto\_generate\_contracts": true,  
"default\_tax\_rate": 21.0,  
"invoice\_prefix": "FAC",  
"quote\_prefix": "QT",  
"contract\_prefix": "CT",  
"gallery\_expiry\_days": 30,  
"watermark\_enabled": true  
}'::jsonb,  
\-- Estadísticas  
total\_projects INTEGER DEFAULT 0,  
total\_revenue DECIMAL(10,2) DEFAULT 0,  
active\_clients INTEGER DEFAULT 0,  
\-- Metadatos  
email\_verified BOOLEAN DEFAULT false,  
verification\_token VARCHAR(255),  
reset\_password\_token VARCHAR(255),  
reset\_password\_expires TIMESTAMP,  
last\_login\_at TIMESTAMP,  
\-- Timestamps  
created\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
updated\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
deleted\_at TIMESTAMP WITH TIME ZONE,  
\-- Índices  
CONSTRAINT chk\_plan CHECK (plan IN ('trial', 'basic', 'pro', 'enterprise')),  
CONSTRAINT chk\_subscription\_status CHECK (  
subscription\_status IN ('active', 'canceled', 'past\_due', 'incomplete')  
)  
);  
\-- Triggers para updated\_at  
CREATE OR REPLACE FUNCTION update\_updated\_at\_column()  
RETURNS TRIGGER AS $$  
BEGIN  
NEW.updated\_at \= CURRENT\_TIMESTAMP;  
RETURN NEW;  
END;  
$$ language 'plpgsql';  
CREATE TRIGGER update\_users\_updated\_at  
BEFORE UPDATE ON users  
FOR EACH ROW  
EXECUTE FUNCTION update\_updated\_at\_column();  
CREATE TABLE clients (  
id SERIAL PRIMARY KEY,  
uuid UUID DEFAULT gen\_random\_uuid() UNIQUE NOT NULL,  
photographer\_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
\-- Información del cliente  
name VARCHAR(255) NOT NULL,  
email VARCHAR(255),  
phone VARCHAR(50),  
secondary\_phone VARCHAR(50),  
\-- Detalles de contacto  
company VARCHAR(255),  
job\_title VARCHAR(255),  
address TEXT,  
city VARCHAR(100),  
postal\_code VARCHAR(20),  
country VARCHAR(2) DEFAULT 'ES',  
\-- Información demográfica (para análisis)  
age\_group VARCHAR(20), \-- '18-25', '26-35', '36-45', '46+'  
referral\_source VARCHAR(100), \-- 'instagram', 'website', 'recommendation', 'other'  
notes TEXT,  
\-- Metadatos de relación  
first\_contact\_date DATE DEFAULT CURRENT\_DATE,  
last\_contact\_date DATE,  
contact\_frequency VARCHAR(20), \-- 'low', 'medium', 'high'  
\-- Etiquetas y categorización  
tags JSONB DEFAULT ''::jsonb,  
client\_type VARCHAR(50) DEFAULT 'individual', \-- 'individual', 'business', 'agency'  
\-- Estadísticas  
total\_projects INTEGER DEFAULT 0,  
total\_spent DECIMAL(10,2) DEFAULT 0,  
average\_project\_value DECIMAL(10,2) DEFAULT 0,  
\-- Estado  
status VARCHAR(20) DEFAULT 'active', \-- 'active', 'inactive', 'archived'  
\-- Timestamps  
created\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
updated\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
\-- Índices  
INDEX idx\_clients\_photographer ON clients(photographer\_id),  
INDEX idx\_clients\_email ON clients(email),  
INDEX idx\_clients\_status ON clients(status),  
\-- Constraints  
CONSTRAINT unique\_client\_email\_per\_photographer  
UNIQUE (photographer\_id, email),  
FOREIGN KEY (photographer\_id) REFERENCES users(id)  
ON DELETE CASCADE  
);  
CREATE TRIGGER update\_clients\_updated\_at  
BEFORE UPDATE ON clients  
FOR EACH ROW  
EXECUTE FUNCTION update\_updated\_at\_column();  
CREATE TABLE projects (  
id SERIAL PRIMARY KEY,  
uuid UUID DEFAULT gen\_random\_uuid() UNIQUE NOT NULL,  
\-- Relaciones  
photographer\_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
client\_id INTEGER NOT NULL REFERENCES clients(id) ON DELETE CASCADE,  
\-- Información básica del proyecto  
title VARCHAR(255) NOT NULL,  
slug VARCHAR(255) NOT NULL,  
event\_type VARCHAR(50) NOT NULL,  
\-- 'wedding', 'corporate', 'portrait', 'family', 'commercial', 'event', 'other'  
\-- Detalles del evento  
event\_date DATE NOT NULL,  
event\_start\_time TIME,  
event\_end\_time TIME,  
location VARCHAR(500),  
venue\_name VARCHAR(255),  
venue\_address TEXT,  
venue\_contact VARCHAR(255),  
\-- Presupuesto y financiero  
budget\_type VARCHAR(20) DEFAULT 'fixed', \-- 'fixed', 'hourly', 'package'  
estimated\_hours INTEGER,  
hourly\_rate DECIMAL(10,2),  
package\_id INTEGER REFERENCES packages(id),  
\-- Fases del proyecto  
phase VARCHAR(50) DEFAULT 'quotation',  
\-- 'quotation', 'contract', 'preparation', 'shooting', 'editing', 'delivery', 'completed'  
status VARCHAR(50) DEFAULT 'pending',  
\-- 'pending', 'confirmed', 'in\_progress', 'completed', 'cancelled', 'on\_hold'  
\-- Valores financieros  
total\_amount DECIMAL(10,2) NOT NULL DEFAULT 0,  
deposit\_amount DECIMAL(10,2) DEFAULT 0,  
deposit\_paid BOOLEAN DEFAULT false,  
deposit\_paid\_at TIMESTAMP WITH TIME ZONE,  
final\_amount\_paid BOOLEAN DEFAULT false,  
final\_paid\_at TIMESTAMP WITH TIME ZONE,  
\-- Métricas de estrés y satisfacción  
stress\_level INTEGER CHECK (stress\_level \>= 1 AND stress\_level \<= 10),  
client\_satisfaction INTEGER CHECK (client\_satisfaction \>= 1 AND client\_satisfaction \<= 5),  
photographer\_satisfaction INTEGER CHECK (photographer\_satisfaction \>= 1 AND photographer\_satisfaction \<= 5),  
\-- Datos para análisis (plan PRO)  
complexity\_score INTEGER DEFAULT 1, \-- 1-5  
weather\_conditions VARCHAR(50),  
team\_size INTEGER DEFAULT 1,  
equipment\_used TEXT, \-- Array de equipos usados  
challenges TEXT, \-- Array de desafíos enfrentados  
success\_factors TEXT, \-- Array de factores de éxito  
\-- Metadatos  
tags JSONB DEFAULT ''::jsonb,  
custom\_fields JSONB DEFAULT '{}'::jsonb,  
internal\_notes TEXT,  
client\_notes TEXT,  
\-- Archivos adjuntos  
moodboard\_urls TEXT,  
reference\_images TEXT,  
contract\_signed\_url VARCHAR(500),  
\-- Fechas importantes  
quote\_sent\_at TIMESTAMP WITH TIME ZONE,  
contract\_signed\_at TIMESTAMP WITH TIME ZONE,  
shooting\_date DATE,  
delivery\_date DATE,  
follow\_up\_date DATE,  
\-- Timestamps  
created\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
updated\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
completed\_at TIMESTAMP WITH TIME ZONE,  
archived\_at TIMESTAMP WITH TIME ZONE,  
\-- Índices  
INDEX idx\_projects\_photographer ON projects(photographer\_id),  
INDEX idx\_projects\_client ON projects(client\_id),  
INDEX idx\_projects\_event\_date ON projects(event\_date),  
INDEX idx\_projects\_status ON projects(status),  
INDEX idx\_projects\_event\_type ON projects(event\_type),  
INDEX idx\_projects\_phase ON projects(phase),  
\-- Constraints  
CONSTRAINT chk\_event\_type CHECK (  
event\_type IN ('wedding', 'corporate', 'portrait', 'family', 'commercial', 'event', 'other')  
),  
CONSTRAINT chk\_status CHECK (  
status IN ('pending', 'confirmed', 'in\_progress', 'completed', 'cancelled', 'on\_hold')  
),  
CONSTRAINT chk\_phase CHECK (  
phase IN ('quotation', 'contract', 'preparation', 'shooting', 'editing', 'delivery', 'completed')  
)  
);  
CREATE TRIGGER update\_projects\_updated\_at  
BEFORE UPDATE ON projects  
FOR EACH ROW  
EXECUTE FUNCTION update\_updated\_at\_column();  
CREATE TABLE quotes (  
id SERIAL PRIMARY KEY,  
uuid UUID DEFAULT gen\_random\_uuid() UNIQUE NOT NULL,  
\-- Relaciones  
project\_id INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,  
photographer\_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
client\_id INTEGER NOT NULL REFERENCES clients(id) ON DELETE CASCADE,  
\-- Información del presupuesto  
quote\_number VARCHAR(50) UNIQUE NOT NULL,  
version INTEGER DEFAULT 1,  
parent\_quote\_id INTEGER REFERENCES quotes(id), \-- Para versiones  
\-- Items del presupuesto (estructura detallada)  
items JSONB NOT NULL DEFAULT ''::jsonb,  
\-- Estructura de cada item:  
\-- {  
\-- "id": "item\_1",  
\-- "description": "Cobertura completa boda",  
\-- "quantity": 1,  
\-- "unit\_price": 1200.00,  
\-- "tax\_rate": 21.0,  
\-- "category": "photography",  
\-- "notes": "Incluye álbum digital"  
\-- }  
\-- Cálculos  
subtotal DECIMAL(10,2) NOT NULL DEFAULT 0,  
tax\_rate DECIMAL(5,2) DEFAULT 21.00,  
tax\_amount DECIMAL(10,2) NOT NULL DEFAULT 0,  
discount\_type VARCHAR(20), \-- 'percentage', 'fixed'  
discount\_value DECIMAL(10,2) DEFAULT 0,  
discount\_reason TEXT,  
total\_amount DECIMAL(10,2) NOT NULL DEFAULT 0,  
\-- Términos y condiciones  
valid\_until DATE DEFAULT (CURRENT\_DATE \+ INTERVAL '30 days'),  
payment\_terms TEXT,  
delivery\_terms TEXT,  
notes TEXT,  
terms\_and\_conditions TEXT,  
\-- Estado y seguimiento  
status VARCHAR(20) DEFAULT 'draft',  
\-- 'draft', 'sent', 'viewed', 'accepted', 'rejected', 'expired', 'converted'  
sent\_at TIMESTAMP WITH TIME ZONE,  
viewed\_at TIMESTAMP WITH TIME ZONE,  
accepted\_at TIMESTAMP WITH TIME ZONE,  
rejected\_at TIMESTAMP WITH TIME ZONE,  
rejection\_reason TEXT,  
\-- Conversión  
converted\_to\_invoice BOOLEAN DEFAULT false,  
invoice\_id INTEGER REFERENCES invoices(id),  
converted\_at TIMESTAMP WITH TIME ZONE,  
\-- PDF y envío  
pdf\_url VARCHAR(500),  
email\_tracking\_id VARCHAR(255),  
open\_count INTEGER DEFAULT 0,  
last\_opened\_at TIMESTAMP WITH TIME ZONE,  
\-- Metadatos  
custom\_fields JSONB DEFAULT '{}'::jsonb,  
tags JSONB DEFAULT ''::jsonb,  
\-- Timestamps  
created\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
updated\_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT\_TIMESTAMP,  
\-- Índices  
INDEX idx\_quotes\_project ON quotes(project\_id),  
INDEX idx\_quotes\_photographer ON quotes(photographer\_id),  
INDEX idx\_quotes\_status ON quotes(status),  
INDEX idx\_quotes\_valid\_until ON quotes(valid\_until),  
INDEX idx\_quotes\_quote\_number ON quotes(quote\_number),  
\-- Constraints  
CONSTRAINT chk\_quote\_status CHECK (  
status IN ('draft', 'sent', 'viewed', 'accepted', 'rejected', 'expired', 'converted')  
),  
\-- Cálculo automático con trigger  
CONSTRAINT valid\_amounts CHECK (  
total\_amount \= (subtotal \- discount\_value) \+ tax\_amount  
)  
);  
\-- Trigger para calcular total\_amount  
CREATE OR REPLACE FUNCTION calculate\_quote\_total()  
RETURNS TRIGGER AS $$  
BEGIN  
\-- Calcular subtotal desde items JSONB  
NEW.subtotal := (  
SELECT COALESCE(SUM((item-\>\>'unit\_price')::DECIMAL \* (item-\>\>'quantity')::DECIMAL), 0\)  
FROM jsonb\_array\_elements(NEW.items) AS item  
);  
\-- Calcular descuento  
DECLARE  
discount DECIMAL(10,2);  
BEGIN  
IF NEW.discount\_type \= 'percentage' AND NEW.discount\_value \> 0 THEN  
discount := NEW.subtotal \* (NEW.discount\_value / 100);  
ELSE  
discount := NEW.discount\_value;  
END IF;  
NEW.discount\_value := discount;  
END;  
\-- Calcular impuestos y total  
NEW.tax\_amount := (NEW.subtotal \- NEW.discount\_value) \* (NEW.tax\_rate / 100);  
NEW.total\_amount := (NEW.subtotal \- NEW.discount\_value) \+ NEW.tax\_amount;  
RETURN NEW;  
END;  
$$ language 'plpgsql';  
CREATE TRIGGER calculate\_quote\_total\_trigger  
BEFORE INSERT OR UPDATE OF items, discount\_type, discount\_value, tax\_rate  
ON quotes  
FOR EACH ROW  
EXECUTE FUNCTION calculate\_quote\_total();  
CREATE TABLE contracts (  
id SERIAL PRIMARY KEY,  
uuid UUID DEFAULT gen\_random\_uuid() UNIQUE NOT NULL,  
\-- Relaciones  
project\_id INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,  
quote\_id INTEGER REFERENCES quotes(id),  
photographer\_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,  
client\_id INTEGER NOT NULL REFERENCES clients(id) ON DELETE CASCADE,  
\-- Información del contrato  
contract\_number VARCHAR(50) UNIQUE NOT NULL,  
version INTEGER DEFAULT 1,  
template\_type VARCHAR(50) DEFAULT 'standard',  
\-- 'standard', 'premium', 'custom', 'wedding', 'corporate'  
\-- Contenido  
title VARCHAR(255) NOT NULL,  
content TEXT NOT NULL,  
variables JSONB DEFAULT '{}'::jsonb,  
\-- Variables dinámicas: {{client\_name}}, {{event\_date}}, etc.  
\-- Firma digital  
signature\_data JSONB,  
\-- Estructura:  
