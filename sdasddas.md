# Especificación API - Fase 2 (Swagger)

A continuación se muestra el diseño API-First para los endpoints de la Fase 2 (y los de la Fase 1). 
GitLab renderiza automáticamente el bloque de código inferior como una interfaz gráfica de Swagger UI.

```openapi
openapi: 3.0.3
info:
  title: API de Ideación Colectiva (CIS)
  description: Documentación de los endpoints requeridos para la Fase 2 (Estadísticas y Votos).
  version: 1.0.0
servers:
  - url: http://localhost:8080
    description: Servidor Local
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    StatsUserVotes:
      type: object
      properties:
        userId:
          type: string
          format: uuid
        userName:
          type: string
        totalVotesCast:
          type: integer
          description: Cantidad total de votos emitidos por el usuario
    StatsIdeaVotes:
      type: object
      properties:
        ideaId:
          type: string
          format: uuid
        title:
          type: string
        totalVotes:
          type: integer
          description: Balance de votos de la idea
    StatsTopicVotes:
      type: object
      properties:
        topicId:
          type: string
          format: uuid
        title:
          type: string
        totalVotes:
          type: integer
    IdeaVoteDetail:
      type: object
      properties:
        ideaId:
          type: string
          format: uuid
        upvotes:
          type: integer
        downvotes:
          type: integer
        totalScore:
          type: integer

security:
  - bearerAuth: []

paths:
  /api/stats/user/votes:
    get:
      summary: Usuarios con más y menos votos
      description: Obtiene los usuarios que más votan y los que menos votan.
      tags:
        - Estadísticas (Fase 2)
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/StatsUserVotes'

  /api/stats/ideas/votes:
    get:
      summary: Ideas con más y menos votos
      description: Ideas ordenadas por cantidad de votos.
      tags:
        - Estadísticas (Fase 2)
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/StatsIdeaVotes'

  /api/stats/topics/votes:
    get:
      summary: Tópicos con más y menos votos
      description: Tópicos ordenados por cantidad de interacciones/votos.
      tags:
        - Estadísticas (Fase 2)
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/StatsTopicVotes'

  /api/ideas/{ideaId}/votes:
    get:
      summary: Obtener votos de una idea
      tags:
        - Votos (Fase 2)
      parameters:
        - name: ideaId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IdeaVoteDetail'
```
