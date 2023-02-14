Swagger is a suite of tools that makes it easy to describe an API. It automatically generates a webpage which details the API's endpoints and schemas.

It can be used by adding it to the app in Program.cs:

`if (app.Environment.IsDevelopment())`
`{`
    `app.UseSwagger();`
    `app.UseSwaggerUI();`
`}`

In this project as there is authorization involved for some endpoints, we also need to specify how that's going to work also in Program.cs:

`builder.Services.AddSwaggerGen(c =>`
`{`

    `c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme`
    `{`
        `Description = "Token only",`
        `Type = SecuritySchemeType.Http,`
        `BearerFormat = "JWT",`
        `In = ParameterLocation.Header,`
        `Scheme = "Bearer"`
    `});`

    `c.AddSecurityRequirement(new OpenApiSecurityRequirement`
    `{`
        `{`
            `new OpenApiSecurityScheme`
            `{`
                `Reference = new OpenApiReference`
                `{`
                    `Type = ReferenceType.SecurityScheme,`
                    `Id = "Bearer"`
                `}`
            `},`
            `new string[] { }`
        `}`
    `});`
`});`