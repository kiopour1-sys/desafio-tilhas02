const formulario = document.querySelector("#cadastro-form");
const campoTelefone = document.querySelector("#telefone");
const campoEmail = document.querySelector("#email");
const campoCpf = document.querySelector("#cpf");
const campoNascimento = document.querySelector("#data-nascimento");
const caixaTermos = document.querySelector("#termos");
const botaoLimpar = document.querySelector("#btn-cancelar");
const mensagemGeral = document.querySelector("#form-feedback");

const mensagensErro = {
  telefone: document.querySelector("#erro-telefone"),
  email: document.querySelector("#erro-email"),
  cpf: document.querySelector("#erro-cpf"),
  dataNascimento: document.querySelector("#erro-data-nascimento"),
  termos: document.querySelector("#erro-termos"),
};

const extrairNumeros = (texto) => texto.replace(/\D/g, "");

const aplicarMascaraData = (valor) => {
  const nums = extrairNumeros(valor).slice(0, 8);
  const partes = [];
  if (nums.length > 0) partes.push(nums.slice(0, 2));
  if (nums.length > 2) partes.push(nums.slice(2, 4));
  if (nums.length > 4) partes.push(nums.slice(4));
  return partes.join("/");
};

const aplicarMascaraCPF = (valor) => {
  const nums = extrairNumeros(valor).slice(0, 11);
  if (nums.length <= 3) return nums;
  if (nums.length <= 6) return `${nums.slice(0, 3)}.${nums.slice(3)}`;
  if (nums.length <= 9) {
    return `${nums.slice(0, 3)}.${nums.slice(3, 6)}.${nums.slice(6)}`;
  }
  return `${nums.slice(0, 3)}.${nums.slice(3, 6)}.${nums.slice(6, 9)}-${nums.slice(9)}`;
};

const aplicarMascaraTelefone = (valor) => {
  const nums = extrairNumeros(valor).slice(0, 11);
  if (!nums.length) return "";
  if (nums.length <= 2) return `(${nums}`;
  const ddd = `(${nums.slice(0, 2)})`;
  if (nums.length <= 6) return `${ddd} ${nums.slice(2)}`;
  if (nums.length <= 10) {
    return `${ddd} ${nums.slice(2, 6)}-${nums.slice(6)}`;
  }
  return `${ddd} ${nums.slice(2, 7)}-${nums.slice(7)}`;
};

function atualizarEstadoErro(elementoInput, elementoErro, aviso) {
  const temErro = Boolean(aviso);
  elementoInput.classList.toggle("is-invalid", temErro);
  elementoErro.textContent = aviso || "";
  return !temErro;
}

function checarTelefone(valor) {
  const texto = valor.trim();
  if (!texto) return "Informe um telefone válido.";
  if (/[a-zA-Z]/.test(texto)) return "O telefone não pode conter letras.";
  const totalDigitos = extrairNumeros(texto).length;
  if (totalDigitos !== 10 && totalDigitos !== 11) {
    return "Informe DDD mais 8 ou 9 dígitos no telefone.";
  }
  return "";
}

function checarEmail(valor) {
  const endereco = valor.trim();
  const padraoEmail = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/;
  return padraoEmail.test(endereco) ? "" : "Digite um endereço de e-mail válido.";
}

function calcularDigitoCPF(baseNumerica, pesoInicial) {
  let acumulado = 0;
  for (let indice = 0; indice < baseNumerica.length; indice++) {
    acumulado += Number(baseNumerica[indice]) * (pesoInicial - indice);
  }
  const resto = (acumulado * 10) % 11;
  return resto === 10 || resto === 11 ? 0 : resto;
}

function checarCPF(valor) {
  const nums = extrairNumeros(valor);
  if (nums.length !== 11) return "O CPF precisa ter 11 dígitos.";
  if (/^(\d)\1{10}$/.test(nums)) return "CPF inválido.";

  const digito1 = calcularDigitoCPF(nums.slice(0, 9), 10);
  const digito2 = calcularDigitoCPF(nums.slice(0, 10), 11);

  if (digito1 !== Number(nums[9]) || digito2 !== Number(nums[10])) {
    return "CPF inválido.";
  }
  return "";
}

function checarDataNascimento(valor) {
  const entrada = valor.trim();
  if (!entrada) return "Informe a data de nascimento.";

  const formatoBr = /^(\d{2})\/(\d{2})\/(\d{4})$/.exec(entrada);
  const formatoIso = /^(\d{4})-(\d{2})-(\d{2})$/.exec(entrada);

  let dia;
  let mes;
  let ano;

  if (formatoBr) {
    [, dia, mes, ano] = formatoBr.map(Number);
  } else if (formatoIso) {
    [, ano, mes, dia] = formatoIso.map(Number);
  } else {
    return "Use o formato DD/MM/AAAA para a data de nascimento.";
  }

  const dataObjeto = new Date(ano, mes - 1, dia);
  const dataValida =
    dataObjeto.getFullYear() === ano &&
    dataObjeto.getMonth() === mes - 1 &&
    dataObjeto.getDate() === dia;

  if (!dataValida || ano < 1900) {
    return "A data de nascimento informada não existe.";
  }

  const agora = new Date();
  const dataAtualSemHora = new Date(agora.getFullYear(), agora.getMonth(), agora.getDate());

  if (dataObjeto > dataAtualSemHora) {
    return "A data de nascimento não pode ser futura.";
  }

  return "";
}

function checarTermos(aceito) {
  return aceito
    ? ""
    : "Marque o aceite dos Termos e Condições e da Política de Privacidade.";
}

const validadoresPorCampo = {
  telefone: () =>
    atualizarEstadoErro(campoTelefone, mensagensErro.telefone, checarTelefone(campoTelefone.value)),
  email: () =>
    atualizarEstadoErro(campoEmail, mensagensErro.email, checarEmail(campoEmail.value)),
  cpf: () =>
    atualizarEstadoErro(campoCpf, mensagensErro.cpf, checarCPF(campoCpf.value)),
  dataNascimento: () =>
    atualizarEstadoErro(
      campoNascimento,
      mensagensErro.dataNascimento,
      checarDataNascimento(campoNascimento.value)
    ),
  termos: () =>
    atualizarEstadoErro(caixaTermos, mensagensErro.termos, checarTermos(caixaTermos.checked)),
};

function executarValidacao(nomeCampo) {
  const funcaoValidacao = validadoresPorCampo[nomeCampo];
  return funcaoValidacao ? funcaoValidacao() : true;
}

campoNascimento.addEventListener("input", () => {
  campoNascimento.value = aplicarMascaraData(campoNascimento.value);
  if (campoNascimento.classList.contains("is-invalid")) {
    executarValidacao("dataNascimento");
  }
});

campoCpf.addEventListener("input", () => {
  campoCpf.value = aplicarMascaraCPF(campoCpf.value);
  if (campoCpf.classList.contains("is-invalid")) {
    executarValidacao("cpf");
  }
});

campoTelefone.addEventListener("input", () => {
  if (!/[a-zA-Z]/.test(campoTelefone.value)) {
    campoTelefone.value = aplicarMascaraTelefone(campoTelefone.value);
  }
  if (campoTelefone.classList.contains("is-invalid")) {
    executarValidacao("telefone");
  }
});

campoEmail.addEventListener("input", () => {
  if (campoEmail.classList.contains("is-invalid")) {
    executarValidacao("email");
  }
});

campoNascimento.addEventListener("blur", () => executarValidacao("dataNascimento"));
campoCpf.addEventListener("blur", () => executarValidacao("cpf"));
campoEmail.addEventListener("blur", () => executarValidacao("email"));
campoTelefone.addEventListener("blur", () => executarValidacao("telefone"));
caixaTermos.addEventListener("change", () => executarValidacao("termos"));

formulario.addEventListener("submit", (evento) => {
  evento.preventDefault();

  const camposParaValidar = ["dataNascimento", "cpf", "email", "telefone", "termos"];
  const resultados = camposParaValidar.map((campo) => executarValidacao(campo));
  const tudoCerto = resultados.every(Boolean);

  if (!tudoCerto) {
    mensagemGeral.textContent = "Revise os campos sinalizados antes de enviar.";
    mensagemGeral.className = "form-feedback error";
    return;
  }

  mensagemGeral.textContent = "Cadastro validado com sucesso!";
  mensagemGeral.className = "form-feedback success";
});

botaoLimpar.addEventListener("click", () => {
  formulario.reset();
  mensagemGeral.textContent = "";
  mensagemGeral.className = "form-feedback";

  Object.keys(validadoresPorCampo).forEach((campo) => {
    const mapaElementos = {
      telefone: [campoTelefone, mensagensErro.telefone],
      email: [campoEmail, mensagensErro.email],
      cpf: [campoCpf, mensagensErro.cpf],
      dataNascimento: [campoNascimento, mensagensErro.dataNascimento],
      termos: [caixaTermos, mensagensErro.termos],
    };
    const [inputEl, erroEl] = mapaElementos[campo];
    atualizarEstadoErro(inputEl, erroEl, "");
  });
});
