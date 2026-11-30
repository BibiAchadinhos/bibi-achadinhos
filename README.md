# bibi-achadinhos
import React, { useState } from 'react';
import {
Wand2, Link as LinkIcon, Instagram, Facebook, Send, MessageSquare,
DollarSign, BookOpen, Check, Copy, Sparkles, ExternalLink, CreditCard
} from 'lucide-react';

export default function BibiAchadinhosApp() {
const [activeTab, setActiveTab] = useState('generator');
const [targetPlatform, setTargetPlatform] = useState('instagram_feed');
const [rawUrl, setRawUrl] = useState('');
const [affiliateTag, setAffiliateTag] = useState('bibiachadinhos-20');
const [triggerWord, setTriggerWord] = useState('QUERO');
const [copied, setCopied] = useState(false);
const [pixKeyType, setPixKeyType] = useState('cpf');
const [pixKey, setPixKey] = useState('123.456.789-00');

const productPreview = {
title: "Air Fryer Quad Fry Elgin 4.2L com Painel Digital",
store: "Mercado Livre",
originalPrice: "R$ 599,00",
discountPrice: "R$ 329,90",
discountPercent: "45% OFF",
imageUrl: "https://images.unsplash.com/photo-1585515320310-259814833e62?auto=format&fit=crop&q=80&w=600"
};

const generatedPost = `✨ ACHADINHO IMPERDÍVEL DA BIBI! ✨

🔥 ${productPreview.title}
💰 De: ~${productPreview.originalPrice}~
✅ Por apenas: *${productPreview.discountPrice}* (${productPreview.discountPercent})

💬 Comente "${triggerWord}" para receber o link direto no seu Direct!

🛒 Ou acesse pelo link oficial:
https://mercadolivre.com.br/secador?ref=${affiliateTag}

#BibiAchadinhos #Achadinhos #Ofertas #Promoção #MercadoLivre #ComprasOnline`;

const copyToClipboard = () => {
navigator.clipboard.writeText(generatedPost);
setCopied(true);
setTimeout(() => setCopied(false), 2000);
};

return (
<div className="min-h-screen bg-[#FDFBF7] text-gray-800 font-sans pb-12">
<style>{`
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:ital,wght@0,600;0,800;1,600&display=swap');

.font-bibi-title {
font-family: 'Playfair Display', serif;
}
.font-bibi-script {
font-family: 'Great Vibes', cursive;
}
.rose-gold-gradient {
background: linear-gradient(135deg, #B76E79 0%, #C87584 50%, #E0A96D 100%);
}
.rose-gold-text {
background: linear-gradient(135deg, #B76E79 0%, #C87584 50%, #E0A96D 100%);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
}
`}</style>

{/* Topo / Header */}
<header className="bg-white border-b border-[#F0E2DE] sticky top-0 z-50 shadow-sm">
<div className="max-w-6xl mx-auto px-4 py-3 flex flex-col sm:flex-row items-center justify-between gap-4">

<div className="flex items-center gap-3">
<div className="relative w-14 h-14 flex items-center justify-center">
<svg className="absolute inset-0 w-full h-full text-[#B76E79]" viewBox="0 0 100 100">
<circle cx="50" cy="50" r="44" fill="none" stroke="currentColor" strokeWidth="2" strokeDasharray="4 2" />
<path d="M50 10 A40 40 0 0 1 90 50" fill="none" stroke="#E0A96D" strokeWidth="2" />
</svg>
<div className="text-center z-10">
<span className="font-bibi-title font-bold text-xl leading-none text-[#B76E79] block">B</span>
</div>
</div>

<div>
<h1 className="font-bibi-title font-bold text-2xl tracking-tight rose-gold-text">
Bibi
</h1>
<span className="font-bibi-script text-2xl text-[#C87584] block -mt-2">
Achadinhos
</span>
</div>
</div>

<nav className="flex items-center gap-1 bg-[#F9F3F1] p-1.5 rounded-full border border-[#E6C5C0] text-sm overflow-x-auto">
<button
onClick={() => setActiveTab('generator')}
className={`px-4 py-2 rounded-full font-medium transition-all flex items-center gap-2 whitespace-nowrap ${
activeTab === 'generator'
? 'rose-gold-gradient text-white shadow-sm'
: 'text-gray-600 hover:text-[#B76E79]'
}`}
>
<Wand2 className="w-4 h-4" />
Gerador de Posts
</button>
<button
onClick={() => setActiveTab('affiliates')}
className={`px-4 py-2 rounded-full font-medium transition-all flex items-center gap-2 whitespace-nowrap ${
activeTab === 'affiliates'
? 'rose-gold-gradient text-white shadow-sm'
: 'text-gray-600 hover:text-[#B76E79]'
}`}
>
<BookOpen className="w-4 h-4" />
Como Ser Afiliado
</button>
<button
onClick={() => setActiveTab('payments')}
className={`px-4 py-2 rounded-full font-medium transition-all flex items-center gap-2 whitespace-nowrap ${
activeTab === 'payments'
? 'rose-gold-gradient text-white shadow-sm'
: 'text-gray-600 hover:text-[#B76E79]'
}`}
>
<CreditCard className="w-4 h-4" />
Pagamentos
</button>
</nav>
</div>
</header>

{/* Conteúdo Principal */}
<main className="max-w-6xl mx-auto px-4 mt-8">

{/* Gerador de Posts */}
{activeTab === 'generator' && (
<div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
<div className="lg:col-span-7 bg-white p-6 rounded-2xl border border-[#F0E2DE] shadow-sm space-y-6">
<div>
<h2 className="font-bibi-title text-xl font-bold text-gray-900 mb-1">
Gerador Automático de Divulgação
</h2>
<p className="text-sm text-gray-500">
Transforme qualquer link em um post pronto com sua tag de afiliado.
</p>
</div>

<div>
<label className="block text-xs font-semibold text-gray-600 uppercase tracking-wider mb-2">
Canal de Destino
</label>
<div className="grid grid-cols-2 sm:grid-cols-4 gap-2">
<button
onClick={() => setTargetPlatform('whatsapp')}
className={`p-3 rounded-xl border text-xs font-medium flex flex-col items-center gap-2 transition-all ${
targetPlatform === 'whatsapp'
? 'border-[#B76E79] bg-[#FDF5F4] text-[#B76E79]'
: 'border-gray-200 hover:border-gray-300 text-gray-600'
}`}
>
<MessageSquare className="w-5 h-5 text-emerald-600" />
WhatsApp
</button>
<button
onClick={() => setTargetPlatform('telegram')}
className={`p-3 rounded-xl border text-xs font-medium flex flex-col items-center gap-2 transition-all ${
targetPlatform === 'telegram'
? 'border-[#B76E79] bg-[#FDF5F4] text-[#B76E79]'
: 'border-gray-200 hover:border-gray-300 text-gray-600'
}`}
>
<Send className="w-5 h-5 text-sky-500" />
Telegram
</button>
<button
onClick={() => setTargetPlatform('instagram_feed')}
className={`p-3 rounded-xl border text-xs font-medium flex flex-col items-center gap-2 transition-all ${
targetPlatform === 'instagram_feed'
? 'border-[#B76E79] bg-[#FDF5F4] text-[#B76E79]'
: 'border-gray-200 hover:border-gray-300 text-gray-600'
}`}
>
<Instagram className="w-5 h-5 text-pink-600" />
Instagram Feed
</button>
<button
onClick={() => setTargetPlatform('facebook')}
className={`p-3 rounded-xl border text-xs font-medium flex flex-col items-center gap-2 transition-all ${
targetPlatform === 'facebook'
? 'border-[#B76E79] bg-[#FDF5F4] text-[#B76E79]'
: 'border-gray-200 hover:border-gray-300 text-gray-600'
}`}
>
<Facebook className="w-5 h-5 text-blue-600" />
Facebook
</button>
</div>
</div>

<div>
<label className="block text-xs font-semibold text-gray-600 uppercase tracking-wider mb-2">
Link do Produto (Shopee, Mercado Livre, Amazon, etc.)
</label>
<div className="relative">
<input
type="text"
value={rawUrl}
onChange={(e) => setRawUrl(e.target.value)}
placeholder="Cole a URL original do produto aqui..."
className="w-full pl-10 pr-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:border-[#B76E79] text-sm"
/>
<LinkIcon className="w-5 h-5 text-gray-400 absolute left-3 top-3.5" />
</div>
</div>

<div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
<div>
<label className="block text-xs font-semibold text-gray-600 uppercase tracking-wider mb-2">
Sua Tag de Afiliado
</label>
<input
type="text"
value={affiliateTag}
onChange={(e) => setAffiliateTag(e.target.value)}
className="w-full px-4 py-2.5 rounded-xl border border-gray-200 focus:outline-none focus:border-[#B76E79] text-sm font-mono"
/>
</div>
<div>
<label className="block text-xs font-semibold text-gray-600 uppercase tracking-wider mb-2">
Gatilho de Comentário (Instagram)
</label>
<input
type="text"
value={triggerWord}
onChange={(e) => setTriggerWord(e.target.value)}
placeholder="Ex: QUERO"
className="w-full px-4 py-2.5 rounded-xl border border-gray-200 focus:outline-none focus:border-[#B76E79] text-sm font-bold uppercase text-[#B76E79]"
/>
</div>
</div>

<button
onClick={copyToClipboard}
className="w-full py-3.5 rounded-xl rose-gold-gradient text-white font-semibold shadow-md hover:opacity-95 transition-all flex items-center justify-center gap-2"
>
{copied ? <Check className="w-5 h-5" /> : <Copy className="w-5 h-5" />}
{copied ? 'Copiado para a Área de Transferência!' : 'Copiar Legenda Formatada'}
</button>
</div>

<div className="lg:col-span-5">
<div className="bg-white rounded-2xl border border-[#F0E2DE] p-5 shadow-sm sticky top-24">
<div className="flex items-center justify-between pb-3 border-b border-gray-100 mb-4">
<span className="text-xs font-bold uppercase tracking-wider text-gray-500 flex items-center gap-1.5">
<Sparkles className="w-4 h-4 text-[#B76E79]" /> Pré-visualização
</span>
<span className="text-xs px-2.5 py-1 rounded-full bg-[#FDF5F4] text-[#B76E79] font-medium border border-[#E6C5C0]">
{targetPlatform.toUpperCase().replace('_', ' ')}
</span>
</div>

<div className="bg-[#FAF8F5] rounded-xl p-4 border border-gray-200/80 space-y-3">
<div className="aspect-square rounded-lg bg-gray-100 overflow-hidden relative">
<img
src={productPreview.imageUrl}
alt="Produto"
className="w-full h-full object-cover"
/>
<div className="absolute top-2 right-2 bg-[#B76E79] text-white text-xs font-bold px-2 py-1 rounded-md shadow">
{productPreview.discountPercent}
</div>
</div>

<pre className="text-xs font-sans text-gray-700 whitespace-pre-wrap leading-relaxed">
{generatedPost}
</pre>
</div>
</div>
</div>
</div>
)}

{/* Como Ser Afiliado */}
{activeTab === 'affiliates' && (
<div className="space-y-6">
<div className="bg-white p-6 rounded-2xl border border-[#F0E2DE] shadow-sm">
<h2 className="font-bibi-title text-2xl font-bold text-gray-900 mb-2">
Guia Oficial de Afiliados
</h2>
<p className="text-sm text-gray-600">
Cadastre-se nas maiores plataformas do mercado para começar a gerar suas comissões.
</p>
</div>

<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
<div className="bg-white p-6 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
<div>
<div className="flex items-center justify-between mb-4">
<span className="font-bold text-lg text-orange-600">Shopee Afiliados</span>
<span className="text-xs bg-orange-50 text-orange-600 px-2.5 py-1 rounded-full font-semibold">
Comissão até 14%
</span>
</div>
<ul className="text-xs text-gray-600 space-y-2 mb-6">
<li className="flex items-center gap-2">✓ Cadastro rápido e aprovação online</li>
<li className="flex items-center gap-2">✓ Milhões de achadinhos de alta conversão</li>
<li className="flex items-center gap-2">✓ Links customizáveis para WhatsApp e redes</li>
</ul>
</div>
<a
href="https://affiliate.shopee.com.br/"
target="_blank"
rel="noreferrer"
className="w-full py-2.5 rounded-xl border border-orange-200 text-orange-600 font-medium text-xs text-center hover:bg-orange-50 transition-all flex items-center justify-center gap-1.5"
>
Cadastrar na Shopee <ExternalLink className="w-3.5 h-3.5" />
</a>
</div>

<div className="bg-white p-6 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
<div>
<div className="flex items-center justify-between mb-4">
<span className="font-bold text-lg text-yellow-600">Mercado Livre</span>
<span className="text-xs bg-yellow-50 text-yellow-700 px-2.5 py-1 rounded-full font-semibold">
Comissão até 13%
</span>
</div>
<ul className="text-xs text-gray-600 space-y-2 mb-6">
<li className="flex items-center gap-2">✓ Entrega mais rápida do Brasil</li>
<li className="flex items-center gap-2">✓ Alta confiabilidade de compra</li>
<li className="flex items-center gap-2">✓ Excelente para eletrodomésticos e casa</li>
</ul>
</div>
<a
href="https://www.mercadolivre.com.br/afiliados/home"
target="_blank"
rel="noreferrer"
className="w-full py-2.5 rounded-xl border border-yellow-200 text-yellow-700 font-medium text-xs text-center hover:bg-yellow-50 transition-all flex items-center justify-center gap-1.5"
>
Cadastrar no Mercado Livre <ExternalLink className="w-3.5 h-3.5" />
</a>
</div>

<div className="bg-white p-6 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
<div>
<div className="flex items-center justify-between mb-4">
<span className="font-bold text-lg text-slate-800">Amazon Associados</span>
<span className="text-xs bg-slate-100 text-slate-800 px-2.5 py-1 rounded-full font-semibold">
Comissão até 15%
</span>
</div>
<ul className="text-xs text-gray-600 space-y-2 mb-6">
<li className="flex items-center gap-2">✓ Maior catálogo global de produtos</li>
<li className="flex items-center gap-2">✓ Comissão por todo o carrinho do cliente</li>
<li className="flex items-center gap-2">✓ Relatórios detalhados em tempo real</li>
</ul>
</div>
<a
href="https://associados.amazon.com.br/"
target="_blank"
rel="noreferrer"
className="w-full py-2.5 rounded-xl border border-slate-200 text-slate-800 font-medium text-xs text-center hover:bg-slate-50 transition-all flex items-center justify-center gap-1.5"
>
Cadastrar na Amazon <ExternalLink className="w-3.5 h-3.5" />
</a>
</div>
</div>
</div>
)}

{/* Pagamentos */}
{activeTab === 'payments' && (
<div className="space-y-6">
<div className="bg-white p-6 rounded-2xl border border-[#F0E2DE] shadow-sm">
<h2 className="font-bibi-title text-2xl font-bold text-gray-900 mb-2">
Configurações de Pagamento e Chave Pix
</h2>
<p className="text-sm text-gray-600">
Gerencie como e onde você recebe os valores e comissões das suas vendas.
</p>
</div>

<div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
<div className="lg:col-span-7 bg-white p-6 rounded-2xl border border-gray-100 shadow-sm space-y-6">
<h3 className="font-bold text-base text-gray-900 flex items-center gap-2">
<DollarSign className="w-5 h-5 text-[#B76E79]" /> Chave Pix Principal
</h3>

<div className="space-y-4">
<div>
<label className="block text-xs font-semibold text-gray-600 uppercase tracking-wider mb-2">
Tipo de Chave
</label>
<select
value={pixKeyType}
onChange={(e) => setPixKeyType(e.target.value)}
className="w-full px-4 py-2.5 rounded-xl border border-gray-200 text-sm focus:outline-none focus:border-[#B76E79]"
>
<option value="cpf">CPF / CNPJ</option>
<option value="email">E-mail</option>
<option value="phone">Celular</option>
<option value="random">Chave Aleatória</option>
</select>
</div>

<div>
<label className="block text-xs font-semibold text-gray-600 uppercase tracking-wider mb-2">
Chave Pix
</label>
<input
type="text"
value={pixKey}
onChange={(e) => setPixKey(e.target.value)}
className="w-full px-4 py-2.5 rounded-xl border border-gray-200 text-sm focus:outline-none focus:border-[#B76E79]"
/>
</div>

<button className="px-6 py-2.5 rounded-xl rose-gold-gradient text-white text-xs font-semibold shadow hover:opacity-95 transition-all">
Salvar Dados de Recebimento
</button>
</div>
</div>

<div className="lg:col-span-5 bg-white p-6 rounded-2xl border border-gray-100 shadow-sm space-y-4">
<h3 className="font-bold text-base text-gray-900 mb-2">
Plataformas Conectadas
</h3>

<div className="space-y-3">
<div className="p-3.5 rounded-xl border border-gray-100 flex items-center justify-between bg-[#FAF8F5]">
<span className="text-xs font-semibold text-gray-700">Mercado Pago</span>
<span className="text-xs px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-medium">
Conectado
</span>
</div>
<div className="p-3.5 rounded-xl border border-gray-100 flex items-center justify-between bg-[#FAF8F5]">
<span className="text-xs font-semibold text-gray-700">Asaas</span>
<span className="text-xs px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-medium">
Conectado
</span>
</div>
<div className="p-3.5 rounded-xl border border-gray-100 flex items-center justify-between bg-[#FAF8F5]">
<span className="text-xs font-semibold text-gray-700">PagBank</span>
<span className="text-xs px-2.5 py-0.5 rounded-full bg-gray-200 text-gray-600 font-medium">
Pendente
</span>
</div>
</div>
</div>

</div>
</div>
)}

</main>
</div>
);
}
