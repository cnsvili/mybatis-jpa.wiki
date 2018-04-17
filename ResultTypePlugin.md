映射规则：

+ 名称匹配默认为驼峰(Java Field)与下划线(SQL Column)

+ 使用@Column注解中name属性指定SQL Column

+ 使用@Transient注解标记非持久化字段(不需要结果集映射的字段)

类型处理:

+ Boolean-->BooleanTypeHandler

+ Enum-->EnumTypeHandler/EnumOrdinalTypeHandler，默认为EnumTypeHandler

+ 使用@Enumerated(EnumType.ORDINAL) 指定为 EnumOrdinalTypeHandler

结果集嵌套:

+ 支持OneToOne

+ 支持OneToMany

e.g.

mybatis.xml

```xml
<configuration>
    <plugins>
	<plugin interceptor="com.mybatis.jpa.plugin.ResultTypePlugin">
	</plugin>
    </plugins>
</configuration>
```

JavaBean

```JAVA
@Entity
public class UserArchive {// <resultMap id="xxx" type="userArchive">

    @Id
    private Long userId;// <id property="id" column="user_id" />
                           
    /** 默认驼峰与下划线转换 */
    private String userName;// <result property="username" column="user_name"/>

    /** 枚举类型 */
    @Enumerated(EnumType.ORDINAL)
    private SexEnum sex;// <result property="sex" column="sex" typeHandler=EnumOrdinalTypeHandler/>

    /** 属性名与列名不一致 */
    @Column(name = "gmt_create")
    private Date createTime;// <result property="createTime" column="gmt_create"/>
}// </resultMap>
```

mapper.xml

```xml
<!-- in xml,declare the resultType -->
<select id="selectById" resultType="userArchive">
	SELECT * FROM t_sys_user_archive WHERE user_id = #{userId}
</select>
```