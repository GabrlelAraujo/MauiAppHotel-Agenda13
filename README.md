# 🏨 MauiAppHotel — Agenda 13

Projeto desenvolvido para a disciplina **Programação Mobile I** do Curso Técnico em Desenvolvimento de Sistemas — Centro Paula Souza.

## 📋 Sobre o Projeto

Aplicativo de reservas hoteleiras desenvolvido com **.NET MAUI**, explorando recursos de interface gráfica e o conceito de **BindingContext** para comunicação entre telas.

## 🖥️ Telas do Aplicativo

| Tela | Descrição |
|------|-----------|
| **Reserva** (Principal) | Formulário completo de reserva com Stepper, DatePicker e Picker |
| **Confirmação** | Exibe os dados da reserva via `BindingContext` |
| **Sobre** | Informações do desenvolvedor e do projeto |

## ⚙️ Componentes Utilizados

- **Stepper** — seleção de número de hóspedes e quartos
- **DatePicker** — seleção de datas de check-in e check-out
- **Picker** — seleção do tipo de quarto
- **BindingContext** — envio de dados da tela Reserva para a tela Confirmação
- **Shell** — navegação entre páginas
- **Frame, Grid, StackLayout** — layout responsivo

## 🚀 Como Executar

### Pré-requisitos
- Visual Studio 2022 (versão 17.8+) com workload **.NET MAUI**
- .NET 8.0 SDK
- Android SDK (para emulador Android) ou iOS/Mac (para iOS)

### Passos

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/MauiAppHotel.git
   ```

2. Abra o arquivo `MauiAppHotel.csproj` no Visual Studio 2022.

3. Selecione o emulador/dispositivo desejado na barra de ferramentas.

4. Pressione **F5** ou clique em **Executar** para iniciar o app.

## 📂 Estrutura do Projeto

```
MauiAppHotel/
├── Models/
│   └── Reserva.cs              # Modelo de dados da reserva
├── Pages/
│   ├── ReservaPage.xaml        # Tela principal (formulário)
│   ├── ReservaPage.xaml.cs
│   ├── ConfirmacaoPage.xaml    # Tela de confirmação (usa BindingContext)
│   ├── ConfirmacaoPage.xaml.cs
│   ├── SobrePage.xaml          # Tela Sobre o App
│   └── SobrePage.xaml.cs
├── Resources/
│   └── Styles/
│       ├── Colors.xaml
│       └── Styles.xaml
├── App.xaml
├── App.xaml.cs
├── AppShell.xaml
├── AppShell.xaml.cs
├── MauiProgram.cs
└── MauiAppHotel.csproj
```

## 🔗 Conceitos Abordados

### BindingContext
O `BindingContext` é usado para passar o objeto `Reserva` da tela principal para a tela de confirmação:

```csharp
// Em ReservaPage.xaml.cs
var confirmacaoPage = new ConfirmacaoPage();
confirmacaoPage.BindingContext = _reserva;   // <-- aqui!
await Navigation.PushAsync(confirmacaoPage);
```

Na tela de confirmação, os elementos XAML se vinculam automaticamente:

```xml
<!-- Em ConfirmacaoPage.xaml -->
<Label Text="{Binding NomeHospede}" />
<Label Text="{Binding DataCheckIn, StringFormat='{0:dd/MM/yyyy}'}" />
```

## 👨‍💻 Desenvolvedor

**Seu Nome** — Técnico em Desenvolvimento de Sistemas  
ETEC — Centro Paula Souza — 2024

---

*Agenda 13 — Imagens e Componentes Diversos de Interface Gráfica*
