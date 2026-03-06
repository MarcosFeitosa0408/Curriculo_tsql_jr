# Curriculo_tsql_jr
Curriculo automatizado

# Generate the user's resume as a PDF using reportlab (platypus)

from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table
from reportlab.lib.styles import getSampleStyleSheet
from reportlab.lib.units import cm
from reportlab.lib import colors

file_path = "/mnt/data/curriculo_marcos_analista_tsql_jr.pdf"

styles = getSampleStyleSheet()
title = Paragraph("<b>Marcos Antônio Feitosa</b>", styles["Title"])

contact = Paragraph(
    """
    São Paulo – SP<br/>
    Email: marcosfeitosa.analista@gmail.com<br/>
    LinkedIn: https://linkedin.com/in/marcosfeitosa-analista<br/>
    GitHub: https://github.com/MarcosFeitosa0408<br/>
    Portfólio 1: https://marcosfeitosa0408.github.io<br/>
    Portfólio 2: https://cosmicdata-reywmdpy.manus.space/
    """,
    styles["Normal"],
)

objective = [
    Paragraph("<b>OBJETIVO</b>", styles["Heading2"]),
    Paragraph(
        "Atuar como Analista T-SQL Jr / Analista de Dados, contribuindo com desenvolvimento, "
        "análise e sustentação de soluções em banco de dados, aplicando SQL, BI e automação "
        "para gerar insights e melhorar processos de negócio.",
        styles["Normal"],
    ),
]

summary = [
    Paragraph("<b>RESUMO PROFISSIONAL</b>", styles["Heading2"]),
    Paragraph(
        "Profissional em transição para a área de Dados e Desenvolvimento, com formação em "
        "Análise e Desenvolvimento de Sistemas e atualmente cursando MBA. Possui experiência "
        "em análise de dados, construção de dashboards e manipulação de bases de dados "
        "utilizando SQL, Power BI e Excel. Perfil analítico, focado em resolução de problemas "
        "e melhoria de processos através de dados.",
        styles["Normal"],
    ),
]

education = [
    Paragraph("<b>FORMAÇÃO</b>", styles["Heading2"]),
    Paragraph("MBA em Tecnologia e Dados (em andamento)", styles["Normal"]),
    Paragraph("Análise e Desenvolvimento de Sistemas – Faculdade Cruzeiro do Sul", styles["Normal"]),
]

skills_data = [
    ["Bancos de Dados", "SQL / T-SQL, Modelagem de Dados, Consultas, Joins, Agregações"],
    ["Análise de Dados", "Power BI, Excel Avançado, Dashboards, Power Query"],
    ["Desenvolvimento", "Python, HTML, CSS, JavaScript"],
    ["Ferramentas", "Git, GitHub, Azure DevOps (conceitos de backlog, sprint e versionamento)"],
]

skills_table = Table(skills_data, colWidths=[6*cm, 11*cm])
skills_table.setStyle([
    ("GRID", (0,0), (-1,-1), 0.5, colors.grey),
    ("BACKGROUND", (0,0), (0,-1), colors.whitesmoke)
])

skills = [
    Paragraph("<b>COMPETÊNCIAS TÉCNICAS</b>", styles["Heading2"]),
    skills_table
]

projects = [
    Paragraph("<b>PROJETOS E PORTFÓLIO</b>", styles["Heading2"]),
    Paragraph(
        "Criação de dashboards interativos para análise de indicadores utilizando Power BI "
        "e transformação de dados para geração de insights.",
        styles["Normal"],
    ),
    Paragraph(
        "Projetos publicados no GitHub envolvendo análise de dados, SQL e visualização de dados.",
        styles["Normal"],
    ),
]

certs = [
    Paragraph("<b>CERTIFICAÇÕES E CURSOS</b>", styles["Heading2"]),
    Paragraph(
        "Análise de Dados com Power BI, Fundamentos e Engenharia de Dados, "
        "Inteligência Artificial aplicada, Excel para análise de dados, "
        "cursos realizados em plataformas como Data Science Academy, DIO e Simplifica.",
        styles["Normal"],
    ),
]

soft = [
    Paragraph("<b>COMPETÊNCIAS COMPORTAMENTAIS</b>", styles["Heading2"]),
    Paragraph(
        "Pensamento analítico, organização de dados, resolução de problemas, "
        "aprendizado contínuo e trabalho em equipe.",
        styles["Normal"],
    ),
]

story = [
    title, Spacer(1,12),
    contact, Spacer(1,20),
    *objective, Spacer(1,16),
    *summary, Spacer(1,16),
    *education, Spacer(1,16),
    *skills, Spacer(1,16),
    *projects, Spacer(1,16),
    *certs, Spacer(1,16),
    *soft
]

doc = SimpleDocTemplate(file_path, pagesize=(21*cm, 29.7*cm))
doc.build(story)

file_path
