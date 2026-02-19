// ========================================
// Gerenciamento de Estado da Aplicação
// ========================================
const AppState = {
    questions: [],
    
    // Carregar perguntas do localStorage
    loadQuestions() {
        const saved = localStorage.getItem('cartorio_questions');
        if (saved) {
            this.questions = JSON.parse(saved);
        } else {
            // Perguntas padrão iniciais
            this.questions = [
                {
                    id: 'q1',
                    label: 'Nome Completo',
                    type: 'text',
                    placeholder: 'Digite seu nome completo como consta no documento',
                    required: true
                },
                {
                    id: 'q2',
                    label: 'CPF',
                    type: 'text',
                    placeholder: '000.000.000-00',
                    required: true
                },
                {
                    id: 'q3',
                    label: 'Data de Nascimento',
                    type: 'date',
                    placeholder: '',
                    required: true
                },
                {
                    id: 'q4',
                    label: 'Endereço Completo',
                    type: 'textarea',
                    placeholder: 'Rua, número, complemento, bairro, cidade, estado, CEP',
                    required: true
                },
                {
                    id: 'q5',
                    label: 'Telefone para Contato',
                    type: 'tel',
                    placeholder: '(00) 00000-0000',
                    required: true
                }
            ];
            this.saveQuestions();
        }
        return this.questions;
    },
    
    // Salvar perguntas no localStorage
    saveQuestions() {
        localStorage.setItem('cartorio_questions', JSON.stringify(this.questions));
    },
    
    // Adicionar nova pergunta
    addQuestion(question) {
        const newQuestion = {
            id: 'q' + Date.now(),
            ...question
        };
        this.questions.push(newQuestion);
        this.saveQuestions();
        return newQuestion;
    },
    
    // Remover pergunta
    removeQuestion(id) {
        this.questions = this.questions.filter(q => q.id !== id);
        this.saveQuestions();
    },
    
    // Obter pergunta por ID
    getQuestion(id) {
        return this.questions.find(q => q.id === id);
    }
};

// ========================================
// Gerenciamento da Interface - Admin
// ========================================
class AdminManager {
    constructor() {
        this.init();
    }
    
    init() {
        this.setupToggle();
        this.setupAddQuestion();
        this.renderQuestionsList();
    }
    
    // Toggle da seção admin
    setupToggle() {
        const toggleBtn = document.getElementById('toggleAdmin');
        const adminContent = document.getElementById('adminContent');
        
        toggleBtn.addEventListener('click', () => {
            adminContent.classList.toggle('hidden');
            toggleBtn.classList.toggle('collapsed');
        });
    }
    
    // Adicionar nova pergunta
    setupAddQuestion() {
        const addBtn = document.getElementById('addQuestionBtn');
        
        addBtn.addEventListener('click', () => {
            const label = document.getElementById('newQuestionLabel').value.trim();
            const type = document.getElementById('newQuestionType').value;
            const placeholder = document.getElementById('newQuestionPlaceholder').value.trim();
            const required = document.getElementById('newQuestionRequired').checked;
            
            if (!label) {
                alert('Por favor, digite o texto da pergunta.');
                return;
            }
            
            const question = {
                label,
                type,
                placeholder,
                required
            };
            
            AppState.addQuestion(question);
            this.renderQuestionsList();
            formManager.renderFormQuestions();
            
            // Limpar campos
            document.getElementById('newQuestionLabel').value = '';
            document.getElementById('newQuestionPlaceholder').value = '';
            document.getElementById('newQuestionRequired').checked = true;
            
            this.showNotification('Pergunta adicionada com sucesso!', 'success');
        });
    }
    
    // Renderizar lista de perguntas
    renderQuestionsList() {
        const container = document.getElementById('questionsList');
        container.innerHTML = '';
        
        AppState.questions.forEach((question, index) => {
            const questionItem = this.createQuestionItem(question, index);
            container.appendChild(questionItem);
        });
    }
    
    // Criar item de pergunta
    createQuestionItem(question, index) {
        const div = document.createElement('div');
        div.className = 'question-item';
        
        div.innerHTML = `
            <div class="question-header">
                <div class="question-label">${index + 1}. ${question.label}</div>
                <div class="question-actions">
                    <button class="btn btn-danger btn-small" onclick="adminManager.removeQuestion('${question.id}')">
                        <i class="fas fa-trash"></i>
                    </button>
                </div>
            </div>
            <div class="question-meta">
                <span class="question-badge badge-type">${this.getTypeLabel(question.type)}</span>
                <span class="question-badge ${question.required ? 'badge-required' : 'badge-optional'}">
                    ${question.required ? 'Obrigatório' : 'Opcional'}
                </span>
            </div>
        `;
        
        return div;
    }
    
    // Remover pergunta
    removeQuestion(id) {
        if (confirm('Tem certeza que deseja remover esta pergunta?')) {
            AppState.removeQuestion(id);
            this.renderQuestionsList();
            formManager.renderFormQuestions();
            this.showNotification('Pergunta removida com sucesso!', 'success');
        }
    }
    
    // Obter label do tipo
    getTypeLabel(type) {
        const labels = {
            'text': 'Texto Curto',
            'textarea': 'Texto Longo',
            'date': 'Data',
            'email': 'E-mail',
            'tel': 'Telefone',
            'number': 'Número'
        };
        return labels[type] || type;
    }
    
    // Mostrar notificação
    showNotification(message, type = 'info') {
        // Implementação simples com alert
        // Pode ser melhorado com toast notifications
        console.log(`[${type.toUpperCase()}] ${message}`);
    }
}

// ========================================
// Gerenciamento do Formulário do Usuário
// ========================================
class FormManager {
    constructor() {
        this.init();
    }
    
    init() {
        this.renderFormQuestions();
        this.setupFormSubmit();
        this.setupClearForm();
    }
    
    // Renderizar perguntas no formulário
    renderFormQuestions() {
        const container = document.getElementById('formQuestions');
        const formActions = document.getElementById('formActions');
        
        if (AppState.questions.length === 0) {
            container.innerHTML = `
                <div class="empty-state">
                    <i class="fas fa-inbox"></i>
                    <p>Nenhuma pergunta configurada ainda.</p>
                    <p class="small">Configure as perguntas na seção acima para começar.</p>
                </div>
            `;
            formActions.style.display = 'none';
            return;
        }
        
        container.innerHTML = '';
        formActions.style.display = 'flex';
        
        AppState.questions.forEach((question, index) => {
            const formGroup = this.createFormGroup(question, index);
            container.appendChild(formGroup);
        });
    }
    
    // Criar grupo de formulário
    createFormGroup(question, index) {
        const div = document.createElement('div');
        div.className = question.required ? 'form-group required' : 'form-group';
        
        const label = document.createElement('label');
        label.setAttribute('for', question.id);
        label.textContent = `${index + 1}. ${question.label}`;
        div.appendChild(label);
        
        let input;
        if (question.type === 'textarea') {
            input = document.createElement('textarea');
        } else {
            input = document.createElement('input');
            input.type = question.type;
        }
        
        input.id = question.id;
        input.name = question.id;
        input.placeholder = question.placeholder || '';
        
        if (question.required) {
            input.required = true;
        }
        
        div.appendChild(input);
        
        return div;
    }
    
    // Configurar envio do formulário
    setupFormSubmit() {
        const form = document.getElementById('documentForm');
        
        form.addEventListener('submit', async (e) => {
            e.preventDefault();
            
            // Coletar dados do formulário
            const formData = this.collectFormData();
            
            // Gerar documento Word
            await this.generateWordDocument(formData);
        });
    }
    
    // Configurar limpeza do formulário
    setupClearForm() {
        const clearBtn = document.getElementById('clearFormBtn');
        
        clearBtn.addEventListener('click', () => {
            if (confirm('Tem certeza que deseja limpar todos os campos?')) {
                document.getElementById('documentForm').reset();
            }
        });
    }
    
    // Coletar dados do formulário
    collectFormData() {
        const formData = {};
        
        AppState.questions.forEach(question => {
            const input = document.getElementById(question.id);
            formData[question.id] = {
                label: question.label,
                value: input.value,
                type: question.type
            };
        });
        
        return formData;
    }
    
    // Gerar documento Word
    async generateWordDocument(formData) {
        const loadingOverlay = document.getElementById('loadingOverlay');
        loadingOverlay.classList.add('active');
        
        try {
            // Criar documento usando docx.js
            const doc = await this.createDocxDocument(formData);
            
            // Gerar blob e fazer download
            const blob = await docx.Packer.toBlob(doc);
            const filename = `Documento_Cartorio_${this.getFormattedDate()}.docx`;
            
            saveAs(blob, filename);
            
            // Mostrar mensagem de sucesso
            setTimeout(() => {
                alert('Documento gerado com sucesso! O download foi iniciado automaticamente.');
            }, 500);
            
        } catch (error) {
            console.error('Erro ao gerar documento:', error);
            alert('Erro ao gerar documento. Por favor, tente novamente.');
        } finally {
            loadingOverlay.classList.remove('active');
        }
    }
    
    // Criar documento DOCX
    async createDocxDocument(formData) {
        const { Document, Paragraph, TextRun, HeadingLevel, AlignmentType, BorderStyle } = docx;
        
        // Criar parágrafos do documento
        const children = [];
        
        // Título do documento
        children.push(
            new Paragraph({
                text: 'DOCUMENTO PARA REGISTRO EM CARTÓRIO',
                heading: HeadingLevel.HEADING_1,
                alignment: AlignmentType.CENTER,
                spacing: { after: 400 }
            })
        );
        
        // Data de geração
        children.push(
            new Paragraph({
                children: [
                    new TextRun({
                        text: `Data de geração: ${this.getFormattedDateTime()}`,
                        italics: true
                    })
                ],
                alignment: AlignmentType.RIGHT,
                spacing: { after: 400 }
            })
        );
        
        // Linha separadora
        children.push(
            new Paragraph({
                text: '',
                border: {
                    bottom: {
                        color: '000000',
                        space: 1,
                        style: BorderStyle.SINGLE,
                        size: 6
                    }
                },
                spacing: { after: 400 }
            })
        );
        
        // Adicionar dados do formulário
        Object.values(formData).forEach((field, index) => {
            // Label da pergunta
            children.push(
                new Paragraph({
                    children: [
                        new TextRun({
                            text: `${index + 1}. ${field.label}`,
                            bold: true,
                            size: 24
                        })
                    ],
                    spacing: { before: 200, after: 100 }
                })
            );
            
            // Resposta
            const responseText = field.value || '(não preenchido)';
            children.push(
                new Paragraph({
                    children: [
                        new TextRun({
                            text: responseText,
                            size: 22
                        })
                    ],
                    spacing: { after: 200 }
                })
            );
        });
        
        // Rodapé
        children.push(
            new Paragraph({
                text: '',
                border: {
                    top: {
                        color: '000000',
                        space: 1,
                        style: BorderStyle.SINGLE,
                        size: 6
                    }
                },
                spacing: { before: 600, after: 200 }
            })
        );
        
        children.push(
            new Paragraph({
                children: [
                    new TextRun({
                        text: 'Documento gerado eletronicamente através do Sistema Gerador de Documentos para Cartório.',
                        italics: true,
                        size: 18
                    })
                ],
                alignment: AlignmentType.CENTER,
                spacing: { after: 200 }
            })
        );
        
        children.push(
            new Paragraph({
                children: [
                    new TextRun({
                        text: 'Este documento é válido para apresentação em cartório.',
                        italics: true,
                        size: 18
                    })
                ],
                alignment: AlignmentType.CENTER
            })
        );
        
        // Criar o documento
        const doc = new Document({
            sections: [
                {
                    properties: {
                        page: {
                            margin: {
                                top: 1440,    // 1 inch = 1440 twips
                                right: 1440,
                                bottom: 1440,
                                left: 1440
                            }
                        }
                    },
                    children: children
                }
            ]
        });
        
        return doc;
    }
    
    // Obter data formatada
    getFormattedDate() {
        const now = new Date();
        const year = now.getFullYear();
        const month = String(now.getMonth() + 1).padStart(2, '0');
        const day = String(now.getDate()).padStart(2, '0');
        return `${year}-${month}-${day}`;
    }
    
    // Obter data e hora formatadas
    getFormattedDateTime() {
        const now = new Date();
        return now.toLocaleString('pt-BR', {
            day: '2-digit',
            month: '2-digit',
            year: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
        });
    }
}

// ========================================
// Inicialização da Aplicação
// ========================================
let adminManager;
let formManager;

document.addEventListener('DOMContentLoaded', () => {
    // Carregar perguntas do estado
    AppState.loadQuestions();
    
    // Inicializar gerenciadores
    adminManager = new AdminManager();
    formManager = new FormManager();
    
    console.log('✅ Aplicação inicializada com sucesso!');
    console.log(`📝 ${AppState.questions.length} perguntas carregadas`);
});
